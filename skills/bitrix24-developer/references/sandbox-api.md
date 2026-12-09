# Writing code for the OIA Shield24 Code Sandbox

## When to use it

Use the sandbox when one answer needs many Bitrix24 calls (read everything that matches, join two lists, aggregate, then return a small summary) or a short write sequence you want to check with a dry run first. For one or two calls, use the normal REST endpoint instead. Your code runs in an isolated Cloudflare Worker with no network, no secrets and no Node. Its only way out is `bx`, and every `bx` call goes through the same method ledger, rate limits and endpoint rules as a public REST call. The sandbox never gives you more than your endpoint key allows.

The Code Sandbox is an add-on and can be off. Then every run is refused (`OIA_ERROR_SANDBOX_NOT_ENABLED`).

## Run a script: `POST /sandbox/v1/run`

Send `Authorization: Bearer <endpoint API key>` and `Content-Type: application/json` to the sandbox base URL the owner gave you. The body is at most 131,072 bytes; unknown fields are ignored.

| Field | Type | Meaning |
| --- | --- | --- |
| `code` | string, required | The module source, at most 65,536 bytes (UTF-8 bytes). |
| `language` | `"ts"` or `"js"` | Types are stripped, never checked. |
| `mode` | `"live"` or `"dry_run"` | `live` is the default. See "Live and dry run". |
| `timeoutMs` | positive integer | The response deadline, default 30,000 ms (30 s), capped by the plan (never above 60,000 ms (60 s)). It is not a kill switch. |
| `maxCalls` | positive integer | Your call budget; clamped to the plan and to the run clamp of 200 calls. |
| `allowWrites` | boolean | Default false. Also clamped by the endpoint's `sandbox_mode`. |
| `maxDeletes` | non-negative integer | Your delete budget, default 0. It only counts when `allowWrites` is true and the endpoint has the delete opt-in (`sandbox_allow_deletes`); it is clamped to the plan's write cap. A delete beyond it is refused `OIA_ERROR_SANDBOX_DELETE_BUDGET`. |

The code is a plain string. The script takes no parameters: to pass values in, write them into the code (build the string with `JSON.stringify(ids)` where the script needs `ids`).

The answer is a JSON object. A refusal has the same shape, with `status: "refused"` and an HTTP error status:

```json
{
  "runId": "uuid",
  "status": "ok",
  "result": { "any": "json" },
  "logs": ["log: hello"],
  "calls": { "total": 3, "reads": 3, "writes": 0, "deletes": 0, "refused": 0, "b24TimeMs": 640 },
  "error": null
}
```

- `status` is `ok`, `error` (the script threw or failed), `timeout` (the response deadline won), `limit` (a budget ended the run, or the result was too large) or `refused` (the run never started: size, guard, syntax, a busy endpoint, a kill switch, overload, quota).
- `result` is what your function returned, as JSON. `error` is `{ "code", "message" }` or `null`.
- `logs` holds your `console.*` output. If it was not ready in time, `logsPending: true` is set and `GET /sandbox/v1/run/{runId}` returns the stored logs (same key; a run of another endpoint, or an unknown id, is `OIA_ERROR_SANDBOX_NOT_FOUND`, 404). `logsTruncated: true` means the log caps were hit.
- On `timeout` the script may still be running and `writesMayBePartiallyApplied: true` is set when a write or delete was already sent. Read the data before you retry.
- `incomplete: true` on an `ok` answer means at least one call was refused `OIA_ERROR_SANDBOX_RATE_SHARE` (the sandbox share of the request rate was used up) and the script carried on: its `result` may be partial. `bx.call` and `bx.list` always throw that error (a list never ends early on its own); do not swallow it, let it end the run or wait `retryAfterMs` and retry a read.
- A refusal that can be retried carries a `Retry-After` header.
- Optional request header `X-OIA-Agent` (up to 64 characters of `A-Z a-z 0-9 . _ / -`) names the agent or tool for usage statistics. The service does not keep your code text, params or results: only a hash of the code and operational numbers; your `logs` stay readable through `GET /sandbox/v1/run/{runId}` for the plan's retention.

## The module

```ts
export default async function (bx) {
  // ... await bx calls ...
  return { any: "JSON value" };   // returned as `result`
}
```

- The module must `export default` a function. `bx` is its only argument. The one allowed import is `import { bx } from "./bx"`, which gives the same client.
- The return value is turned into JSON text inside the isolate. `undefined` becomes `null`; `Date` becomes an ISO string. A function, BigInt, symbol, `Map`, `Set`, class instance, typed array, `NaN`, `Infinity` or a cycle is an error (`OIA_ERROR_SANDBOX_RESULT_INVALID`). The result may be at most 262,144 characters: aggregate in the script and return a summary, not raw lists.
- `console.log`, `info`, `warn`, `error` and `debug` are captured: at most 200 lines and 32,768 bytes in total.
- `JSON`, `Math`, `Date`, `Promise`, `Map`, `Set`, `Intl` and `setTimeout` work. `fetch`, sockets, `eval`, `new Function`, WebAssembly compilation, `Buffer`, `process` and every `node:` module do not.

## What the static checks refuse

Before anything runs, the code is parsed (TypeScript is stripped for both languages) and checked. The run is refused with `OIA_ERROR_SANDBOX_GUARD` for:

- any import whose specifier is not exactly `./bx` (so no packages, no URLs, no `node:` modules), and an import with attributes or a phase;
- dynamic `import(...)`, whatever the argument, and `import.meta`;
- `export * from "..."`;
- the identifier `require` anywhere in the code, even inside a string or comment (rename it).

It is refused with `OIA_ERROR_SANDBOX_SYNTAX` when the code does not parse and with `OIA_ERROR_SANDBOX_CODE_TOO_LARGE` over 65,536 bytes. At run time, `eval`, `new Function`, `fetch`, network sockets and Node APIs fail: there is nothing to import and nothing to reach.

## The `bx` client

`bx` talks to Bitrix24 REST through OIA Shield24. Method names are the Bitrix24 REST names. Every argument must be plain JSON (at most depth 8, 262,144 bytes, 20,000 nodes and 2,000 keys); a bigger one is `OIA_ERROR_SANDBOX_BAD_PARAMS`. Use the interfaces below (also in `bx.d.ts`, with the full list of method names):

```ts
/** Thrown by every `bx` method on failure (not by `batch` per-command errors). `error.name === "BxError"`. */
export interface BxError extends Error {
  /** `OIA_ERROR_SANDBOX_*`, or the gateway's `OIA_ERROR_*` / a Bitrix24 error code passed through. */
  code: string;
  /** The HTTP status the failure would have had. */
  status: number;
  /** Set on a rate-limit style failure: wait this long before retrying a read. */
  retryAfterMs?: number;
  /** Set when the run is over: every later `bx` call throws the same error with no request. */
  fatal?: true;
}

export interface BxBatchResult {
  /** Result of each command, by the key you gave it. A `dry_run` write is `{ dry_run: true }`. */
  results: Record<string, unknown>;
  /** A command that failed lands here and does NOT throw. */
  errors: Record<string, { code: string; message: string }>;
  total: Record<string, number>;
  next: Record<string, number>;
}

export interface Bx {
  /** The `result` of the Bitrix24 answer. Throws BxError on failure. */
  call<T = unknown>(method: BxMethodName, params?: Record<string, unknown>): Promise<T>;
  /** The whole Bitrix24 body: `{ result, total?, next?, time? }`. Use it for paging by hand. */
  raw(method: BxMethodName, params?: Record<string, unknown>): Promise<{ result: unknown; total?: number; next?: number; time?: unknown }>;
  /** 1 to 50 commands, `{ key: [method, params?] }`, one request. Keys are 1-64 characters of A-Z a-z 0-9 _ -. No nested batch. */
  batch(cmds: Record<string, [BxMethodName, Record<string, unknown>?]>, opts?: { halt?: boolean }): Promise<BxBatchResult>;
  /** Offset paging (`start`, then the answer's `next`), at most `max` (default and cap 10,000) records. `keyset: { field }` switches to keyset paging on that field (`order` and `filter` on it, `start: -1`). */
  list<T = unknown>(method: BxMethodName, params?: Record<string, unknown>, opts?: { max?: number; keyset?: { field: string } }): AsyncIterable<T>;
}

/** The module is `export default async function (bx: Bx) { ... }`. The only import allowed is `import { bx } from "./bx"`. */
export type SandboxMain = (bx: Bx) => Promise<unknown> | unknown;

/** What `import { bx } from "./bx"` gives you: the same client as the argument of the default export. */
export const bx: Bx;
export default bx;
```

- `bx.call` returns Bitrix24's `result` and throws a `BxError` on any failure. Use `bx.raw` when you need `next` or `total`.
- `bx.list` pages by offset: it sends `start` (0, then the `next` the previous answer carried) and stops when an answer has no `next`, so it works with every list method and any field casing; pages are 50 records (set by Bitrix24). It stops at `max` records (default and cap 10,000). Pass your own `order` and `filter`, but not `start`. For a very large table pass `{ keyset: { field: "id" } }` as the options: it then orders by that field ASC, filters `>field` for each next page and sends `start: -1`, which avoids the total count; spell the field the way the method does (`id` for `crm.item.*`, `ID` for the legacy `crm.deal.*`) and do not pass your own `order`. Rows are taken from a plain array, `result.items` or `result.tasks`.
- `bx.batch` sends up to 50 commands in one request. All of them count against the call budget (and writes against the write budget) as one all-or-nothing unit. A command that fails does not throw: look in `errors`. Pass `{ halt: true }` to stop at the first error. A batch cannot contain a batch.
- At most 2 calls run at the same time; more wait inside the client. Awaiting them one by one is fine.
- Calls are paced by the endpoint's rate limit and the sandbox may use only half of it, so a run makes about (requests per minute x 0.5 x seconds of deadline) / 60 calls. Ask for fewer, bigger calls: select only the fields you need, filter in the request, and prefer `bx.batch`.
- The methods the ledger can grant are listed in `bx.d.ts`. Event-subscription methods (the `event.` namespace) and other methods OIA Shield24 answers itself are refused with `OIA_ERROR_SANDBOX_METHOD_DENIED`, also inside a batch.
- **Sensitive methods are never run, in any mode.** A method that moves money (`money`), sends to the outside world (`external`), changes who may do what (`permissions`), starts or steers a workflow (`workflow`) or changes the configuration of the app or portal (`config`: custom fields, pipelines and statuses, currencies, templates, card layouts) is refused with `OIA_ERROR_SANDBOX_METHOD_SENSITIVE`, alone or inside a batch, also in `dry_run`, whatever the endpoint grants. It is not fatal. Ordinary record changes (`crm.deal.add`, `tasks.task.add`) are plain writes. Do not try to work around a refusal; tell the user the step has to be done by hand in Bitrix24.

## Live and dry run

- `mode: "live"` sends every call to Bitrix24.
- `mode: "dry_run"` sends reads and answers every write or delete with `{ "dry_run": true }` without sending it. Use it to see what a script would do. In a batch the writes are removed and come back as `{ dry_run: true }` under their own keys; a batch whose reads reference (`$result[key]`) a removed write is refused with `OIA_ERROR_SANDBOX_BAD_PARAMS`.
- `dry_run` still needs `allowWrites: true` to contain writes, so it cannot be used to probe past a read-only endpoint. Without `allowWrites`, a write is refused in both modes (`OIA_ERROR_SANDBOX_WRITES_DISABLED`).
- A write or delete answered with `{ "dry_run": true }` spends nothing: it is not counted in `calls` (`total`, `writes`, `deletes` stay 0 for it) and uses neither the call budget nor the write or delete budget (a delete still needs `maxDeletes` above 0 to be allowed at all). Only the reads of a dry run are sent and counted. So a dry run cannot tell you whether the live run will fit its budgets: count the writes in `result` yourself.
- Recommended for any write: run once with `mode: "dry_run"` and `allowWrites: true`, check `result` and the reads in `calls`, then run the same code with `mode: "live"`.
- A write is never retried for you: it is sent at most once, and a Bitrix24 write has no idempotency key, so retrying one can duplicate it. After a `timeout`, a failed write or `writesMayBePartiallyApplied`, read the data first.

### How a call is classified

The class of a method is the highest of its class in the methods ledger (read, create, update, delete or other) and a name guard. A method with no class in the ledger **counts as a write**: it needs `allowWrites`, uses the write budget in `live`, and in `dry_run` is answered synthetically and spends nothing. A method whose last name segment starts with a delete word (`delete`, `remove`, `unbind`, `unregister`, `clear`, `purge`, `destroy`, `truncate`, `drop`, `erase`, `wipe`, `detach`, `revoke`, `uninstall`, `unlink`, `kick`, `terminate`, `cancel`, `reset`, `unset`) or contains `delete` or `remove` is a delete, and so is every bulk method (the ledger tags them).

The methods ledger is complete today (`operationsComplete` is true): every allowed method is classified as read, create, update, delete or other.

The methods classified as reads right now are listed in the public copy of this reference: https://oia-shield24.infinitybht.app/agents/code-sandbox/SKILL.md

## Budgets and limits

Every run reserves its budgets up front. The call after a budget is spent is a **fatal** error: the run is over, and every later `bx` call throws the same `BxError` at once without sending anything. A refused write or delete is fatal too, also in `dry_run`: a script that tries what it was not granted stops, so it cannot go on half done. `OIA_ERROR_SANDBOX_WRITES_DISABLED` is the one refusal that is not fatal, so a read-only run can recover from it.

| Limit | Name | Value | Note |
| --- | --- | --- | --- |
| HTTP request body | `BODY_MAX_BYTES` | 131,072 bytes (128 KB) | larger bodies are refused |
| Code size | `CODE_MAX_BYTES` | 65,536 bytes (64 KB) | UTF-8 bytes, checked before any parsing |
| Argument depth (every `bx` argument) | `PARAM_MAX_DEPTH` | 8 | nesting levels |
| Argument size (every `bx` argument) | `PARAM_MAX_BYTES` | 262,144 bytes (256 KB) | as JSON |
| Argument nodes | `PARAM_MAX_NODES` | 20,000 | values in the JSON tree |
| Argument keys | `PARAM_MAX_KEYS` | 2,000 | object keys in total |
| Result size | `RESULT_MAX_CHARS` | 262,144 characters | the JSON text of the returned value |
| Log lines | `LOG_MAX_LINES` | 200 | more lines are dropped and `logsTruncated` is set |
| Log size | `LOG_MAX_BYTES` | 32,768 bytes (32 KB) | across all lines |
| Records per `bx.list` | `LIST_MAX_RECORDS` | 10,000 | default and cap of `max` |
| Page size of `bx.list` | `LIST_PAGE` | 50 | records per request |
| Commands per `bx.batch` | `BATCH_MAX` | 50 | at least 1 |
| Calls per run (clamp) | `RUN_CALLS_HARD_CAP` | 200 | `maxCalls` never exceeds it, whatever the plan allows |
| Calls in flight | `MAX_IN_FLIGHT` | 2 | per run |
| Write budget, default | `DEFAULT_WRITES` | 50 | a batch of N writes costs N; `maxWrites` is set by the endpoint and plan, not the request |
| Delete budget, default | `DEFAULT_DELETES` | 0 | 0 unless the endpoint opts in; a refused delete ends the run |
| Response deadline, default | `DEFAULT_TIMEOUT_MS` | 30,000 ms (30 s) | `timeoutMs`; async work only, not a kill |
| Response deadline, global cap | `PLAN_TIMEOUT_CAP_MS` | 60,000 ms (60 s) | the plan can lower it further |
| CPU time per run, cap | `CPU_MS` | 5,000 ms (5 s) | a tight loop ends in `OIA_ERROR_SANDBOX_CPU` (waiting for `bx` does not count) |
| Concurrent runs per endpoint | `ENDPOINT_RUNS` | 1 | another run is refused `OIA_ERROR_SANDBOX_BUSY` |
| Concurrent runs per tenant | `TENANT_RUNS` | 4 | across all endpoints |

The plan sets the caps (calls, writes, deadline, CPU, monthly runs); they are all 0 while the add-on is off for a plan. Ask for what you need and read `calls` in the answer. The endpoint and the plan can only lower your budgets, never raise them.

## Error codes

Errors reach your script as a `BxError` (`name`, `code`, `status`, and `retryAfterMs` or `fatal` when set) and, when they end the run, come back as `error.code` in the answer. A gateway or Bitrix24 error is passed through with its own `OIA_ERROR_*` or Bitrix24 code. "Fatal" means that the run is over.

| Code | HTTP | Fatal | Where | What to do |
| --- | --- | --- | --- | --- |
| `OIA_ERROR_SANDBOX_BAD_PARAMS` | 400 | no | script or request | A request field or a `bx` argument is invalid (wrong type, over the argument limits, bad batch key, nested batch, a `$result` reference to a skipped dry_run write). Fix the call; retrying it unchanged fails the same way. |
| `OIA_ERROR_SANDBOX_BATCH_SIZE` | 400 | no | script | `bx.batch` takes 1 to 50 commands. Split larger batches. |
| `OIA_ERROR_SANDBOX_CALL_BUDGET` | 429 | yes | script | The run's call budget is spent. Fatal: every later `bx` call throws the same error with no request. Finish with what you have, or run again with a higher `maxCalls` (never above the cap). |
| `OIA_ERROR_SANDBOX_WRITES_DISABLED` | 403 | no | script | The run does not allow writes (`allowWrites` is false or the endpoint is read-only). Not fatal: catch it and keep reading. Note that a method the ledger has not classified as a read counts as a write. |
| `OIA_ERROR_SANDBOX_WRITE_BUDGET` | 429 | yes | script | The write budget is spent or is 0 (a refused write ends the run, also in `dry_run`). Fatal. Keep the number of writes under the budget, or batch them. |
| `OIA_ERROR_SANDBOX_DELETE_BUDGET` | 403 | yes | script | Deletes, bulk methods and methods that act like a delete need a delete budget, which is 0 unless the endpoint opts in (fatal). Do not delete from a script unless the owner enabled it. |
| `OIA_ERROR_SANDBOX_RUN_CLOSED` | 410 | yes | script | The run's deadline passed or the run was closed. Fatal. Stop; anything you still send is refused. |
| `OIA_ERROR_SANDBOX_RATE_SHARE` | 429 | no | script | The sandbox's share of the request rate is used up (or more than 2 calls were in flight). Not fatal and carries `retryAfterMs`: wait that long, then retry a READ once or twice. If your code swallows this error the run still ends `ok` but with `incomplete: true`; the share is split between the tenant's concurrent runs. Never auto-retry a write. |
| `OIA_ERROR_SANDBOX_BUSY` | 429 | no | request | Another run holds this endpoint (one run per endpoint, 4 per tenant). Wait for `Retry-After` and send the run again. |
| `OIA_ERROR_SANDBOX_OVERLOADED` | 503 | no | request | The sandbox shed load; no quota was used. Retry later with a delay. |
| `OIA_ERROR_SANDBOX_KILLED` | 423 | no | script or request | An operator switched the sandbox off for this endpoint, tenant or globally. Fatal inside a script. Do not retry; tell the owner. |
| `OIA_ERROR_SANDBOX_TOKEN` | 401 | no | script | The run's token was refused (expired or invalid). Fatal. Start a new run. |
| `OIA_ERROR_SANDBOX_CODE_TOO_LARGE` | 413 | no | request | The code is over the size cap (or the body is over 128 KB). Send less code; read data with `bx`, do not embed it. |
| `OIA_ERROR_SANDBOX_RESULT_TOO_LARGE` | 413 | no | run response | The returned JSON is over the result cap. Aggregate, filter or page inside the script and return a summary. |
| `OIA_ERROR_SANDBOX_RESULT_INVALID` | 422 | no | run response | The return value is not plain JSON (a function, BigInt, symbol, Map, Set, class instance, typed array, NaN, Infinity or a cycle). The message names the path. Return plain objects, arrays, strings, numbers, booleans and null. |
| `OIA_ERROR_SANDBOX_GUARD` | 422 | no | request | The static checks refused the code (an import other than `./bx`, dynamic `import()`, `import.meta`, `export * from`, the identifier `require`). See "What the static checks refuse". |
| `OIA_ERROR_SANDBOX_SYNTAX` | 422 | no | request | The code does not parse as TypeScript or JavaScript. Fix the syntax; the message has the first parser line. |
| `OIA_ERROR_SANDBOX_TIMEOUT` | 504 | no | run response | The response deadline passed with async work pending. `calls` shows what ran; `writesMayBePartiallyApplied: true` means a write may still land. READ the data before you retry, and never repeat a write blindly. |
| `OIA_ERROR_SANDBOX_RUN_FAILED` | 500 | no | run response | The script threw an error that is not a sandbox code (your own `throw`, a `TypeError`, an out-of-memory kill). Read `error.message` and fix the code. Do not retry unchanged. |
| `OIA_ERROR_SANDBOX_INTERNAL` | 500 | no | run response | An internal error in the sandbox. Retry once; if it persists, report the `runId`. |
| `OIA_ERROR_SANDBOX_CPU` | 500 | no | run response | The script used more CPU than the limit allows (a tight loop). Do less work per run: page, filter in the request, return less. UNVERIFIED in production until the first deploy. |
| `OIA_ERROR_SANDBOX_NOT_ENABLED` | 403 | no | request | The Code Sandbox is not enabled for this plan or this endpoint. Do not retry; ask the owner to enable it. |
| `OIA_ERROR_SANDBOX_RUN_QUOTA` | 429 | no | request | The monthly run quota is used up. Do not retry before the quota resets. |
| `OIA_ERROR_SANDBOX_RUN_RATE` | 429 | no | request | Too many runs were started in the last minute for this endpoint or account (the limit depends on the plan). Wait for the Retry-After header (seconds) and start the run again; the refused run was not counted against the monthly quota. |
| `OIA_ERROR_SANDBOX_ENDPOINT_MODE` | 403 | no | request | The sandbox only works on API-key endpoints without a custom hostname. Use another endpoint. |
| `OIA_ERROR_SANDBOX_METHOD_DENIED` | 403 | no | script | The method is one OIA Shield24 answers itself or that acts on the event-subscription surface (the `event.` namespace and other virtual methods); a script cannot call it, also not inside a batch. Not fatal. Use a different method. |
| `OIA_ERROR_SANDBOX_METHOD_SENSITIVE` | 403 | no | script | The method moves money, sends to the outside world, changes permissions, starts a workflow or changes the app or portal configuration (the message names the class: money, external, permissions, workflow, config). A script cannot call it, also not inside a batch or in dry_run. Not fatal; the rest of the run continues. Tell the user this step has to be done by hand in Bitrix24. |
| `OIA_ERROR_SANDBOX_OPERATIONS_INCOMPLETE` | 403 | no | request | `read_write` is unavailable until the methods ledger classifies every method as read, create, update or delete. Run in read-only mode or wait. |
| `OIA_ERROR_SANDBOX_POLICY_MISMATCH` | 503 | no | request | The sandbox and the gateway run different method ledgers (a deploy is in progress). Retry in a few seconds. |
| `OIA_ERROR_SANDBOX_NOT_FOUND` | 404 | no | GET /sandbox/v1/run/:runId | No such run: the id is unknown, has expired, or belongs to another endpoint. |

## Worked examples

Each example is complete and is checked against the sandbox's own static checks and argument validation whenever this file is generated. `crm.item.list` and the other `crm.item.*` methods are only a sample: use the entity and fields of the task.

### Paged read

Read everything that matches and return only what the caller needs.

```ts example name="paged read"
export default async function (bx) {
  const deals = [];
  for await (const d of bx.list("crm.item.list", {
    entityTypeId: 2,
    select: ["id", "title", "opportunity"],
    filter: { ">opportunity": 0 },
  }, { max: 500 })) {
    deals.push(d);
  }
  const total = deals.reduce((sum, d) => sum + Number(d.opportunity), 0);
  console.log("read " + deals.length + " deals");
  return { count: deals.length, total };
}
```

### Batch read

Two independent lists in one request. `errors` holds a failed command; it does not throw.

```ts example name="batch read"
export default async function (bx) {
  const r = await bx.batch({
    deals: ["crm.item.list", { entityTypeId: 2, select: ["id", "title"], filter: { stageSemanticId: "P" } }],
    contacts: ["crm.item.list", { entityTypeId: 3, select: ["id", "name"] }],
  });
  if (Object.keys(r.errors).length > 0) return { failed: r.errors };
  return {
    deals: r.results.deals.items.length,
    contacts: r.results.contacts.items.length,
  };
}
```

### Dry run first, then the write

The same code is sent twice: first with `mode: "dry_run"` and `allowWrites: true`, then, once `result` looks right, with `mode: "live"` and `allowWrites: true`. Keep the number of writes under the write budget (the default is 50).

```ts example name="dry_run-first write"
export default async function (bx) {
  const rows = await bx.call("crm.item.list", {
    entityTypeId: 2,
    select: ["id", "title"],
    filter: { stageSemanticId: "P" },
  });
  const todo = rows.items.slice(0, 20);
  if (todo.length === 0) return { planned: 0 };
  const cmds = {};
  for (const d of todo) {
    cmds["u" + d.id] = ["crm.item.update", { entityTypeId: 2, id: d.id, fields: { comments: "reviewed" } }];
  }
  const r = await bx.batch(cmds);
  return {
    planned: todo.length,
    failed: Object.keys(r.errors),
    dryRun: Object.values(r.results).every((v) => v && v.dry_run === true),
  };
}
```

### Handle RATE_SHARE and stop before TIMEOUT

`OIA_ERROR_SANDBOX_RATE_SHARE` is not fatal and carries `retryAfterMs`: wait, then retry the READ. Never retry a write this way. To stay under the response deadline, stop paging early and say so in the result: a run that returns in time is an `ok` run with a partial result, a run that does not is a `timeout`.

```ts example flaky name="handle RATE_SHARE and TIMEOUT"
async function withRetry(fn) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await fn();
    } catch (e) {
      const retryable = e && e.code === "OIA_ERROR_SANDBOX_RATE_SHARE" && !e.fatal;
      if (!retryable || attempt >= 3) throw e;
      await new Promise((resolve) => setTimeout(resolve, Math.min(e.retryAfterMs || 500, 2000)));
    }
  }
}

export default async function (bx) {
  const started = Date.now();
  const ids = [];
  let start = 0;
  while (true) {
    const page = await withRetry(() => bx.raw("crm.item.list", { entityTypeId: 2, select: ["id"], start }));
    for (const d of page.result.items) ids.push(d.id);
    if (page.next === undefined) return { ids, partial: false };
    if (Date.now() - started > 20000) return { ids, partial: true, next: page.next };
    start = page.next;
  }
}
```

### Summarize before returning

Do the aggregation in the script. A summary is cheap to return; thousands of rows hit the result cap.

```ts example name="summarize before returning"
export default async function (bx) {
  const byStage = {};
  for await (const d of bx.list("crm.item.list", { entityTypeId: 2, select: ["id", "stageId", "opportunity"] }, { max: 2000 })) {
    const s = String(d.stageId);
    byStage[s] = byStage[s] || { count: 0, sum: 0 };
    byStage[s].count += 1;
    byStage[s].sum += Number(d.opportunity) || 0;
  }
  return byStage;
}
```

## Checklist before you send

1. The code has `export default async function (bx)` and returns plain JSON.
2. The only import, if any, is `./bx`; the word `require` is not in the code.
3. Reads select only the fields needed and filter in the request.
4. Writes: `allowWrites: true`, a dry run first, and fewer writes than the budget.
5. You handle `OIA_ERROR_SANDBOX_RATE_SHARE` on reads and keep a time budget under `timeoutMs`.
6. On any failure, read `error.code` in the table above and act on its advice.
