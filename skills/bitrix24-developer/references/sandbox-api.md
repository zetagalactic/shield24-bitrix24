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

Methods classified as reads right now (a trailing `.*` is a family): `access.name`, `biconnector.dataset.fields`, `biconnector.dataset.get`, `biconnector.dataset.list`, `biconnector.source.fields`, `biconnector.source.get`, `biconnector.source.list`, `biconnector.table.fields`, `biconnector.table.get`, `biconnector.table.list`, `bizproc.task.list`, `bizproc.workflow.instance.list`, `bizproc.workflow.instances`, `bizproc.workflow.template.list`, `booking.v1.booking.client.list`, `booking.v1.booking.externaldata.list`, `booking.v1.booking.get`, `booking.v1.booking.list`, `booking.v1.clienttype.list`, `booking.v1.resource.get`, `booking.v1.resource.list`, `booking.v1.resource.slots.list`, `booking.v1.resourcetype.get`, `booking.v1.resourcetype.list`, `booking.v1.waitlist.client.list`, `booking.v1.waitlist.externaldata.list`, `booking.v1.waitlist.get`, `booking.v1.waitlist.list`, `calendar.accessibility.get`, `calendar.event.get`, `calendar.event.get.nearest`, `calendar.event.getbyid`, `calendar.meeting.status.get`, `calendar.resource.booking.list`, `calendar.resource.list`, `calendar.section.get`, `calendar.settings.get`, `calendar.user.settings.get`, `call.followup.field.get`, `call.followup.field.list`, `call.followup.get`, `call.followup.list`, `catalog.catalog.field.get`, `catalog.catalog.field.list`, `catalog.catalog.get`, `catalog.catalog.getfields`, `catalog.catalog.isoffers`, `catalog.catalog.list`, `catalog.contractor.field.get`, `catalog.contractor.field.list`, `catalog.document.contractor.field.get`, `catalog.document.contractor.field.list`, `catalog.document.contractor.list`, `catalog.document.element.field.get`, `catalog.document.element.field.list`, `catalog.document.element.getfields`, `catalog.document.element.list`, `catalog.document.field.get`, `catalog.document.field.list`, `catalog.document.get`, `catalog.document.getfields`, `catalog.document.list`, `catalog.document.mode.field.get`, `catalog.document.mode.field.list`, `catalog.document.mode.status`, `catalog.document.type.field.get`, `catalog.document.type.field.list`, `catalog.document.type.list`, `catalog.document.userfield.field.get`, `catalog.document.userfield.field.list`, `catalog.document.userfield.list`, `catalog.documentcontractor.getfields`, `catalog.documentcontractor.list`, `catalog.enum.getroundtypes`, `catalog.enum.getstoredocumenttypes`, `catalog.extra.field.get`, `catalog.extra.field.list`, `catalog.extra.get`, `catalog.extra.getfields`, `catalog.extra.list`, `catalog.measure.field.get`, `catalog.measure.field.list`, `catalog.measure.get`, `catalog.measure.getfields`, `catalog.measure.list`, `catalog.price.field.get`, `catalog.price.field.list`, `catalog.price.get`, `catalog.price.getfields`, `catalog.price.list`, `catalog.pricetype.field.get`, `catalog.pricetype.field.list`, `catalog.pricetype.get`, `catalog.pricetype.getfields`, `catalog.pricetype.group.field.get`, `catalog.pricetype.group.field.list`, `catalog.pricetype.group.list`, `catalog.pricetype.lang.field.get`, `catalog.pricetype.lang.field.list`, `catalog.pricetype.lang.get`, `catalog.pricetype.lang.getlanguages`, `catalog.pricetype.lang.list`, `catalog.pricetype.list`, `catalog.pricetypegroup.getfields`, `catalog.pricetypegroup.list`, `catalog.pricetypelang.get`, `catalog.pricetypelang.getfields`, `catalog.pricetypelang.getlanguages`, `catalog.pricetypelang.list`, `catalog.product.field.get`, `catalog.product.field.list`, `catalog.product.fields.getbyfilter`, `catalog.product.get`, `catalog.product.getfieldsbyfilter`, `catalog.product.image.field.get`, `catalog.product.image.field.list`, `catalog.product.image.get`, `catalog.product.image.list`, `catalog.product.list`, `catalog.product.offer.download`, `catalog.product.offer.field.get`, `catalog.product.offer.field.list`, `catalog.product.offer.get`, `catalog.product.offer.getfieldsbyfilter`, `catalog.product.offer.list`, `catalog.product.property.enum.field.get`, `catalog.product.property.enum.field.list`, `catalog.product.property.enum.get`, `catalog.product.property.enum.list`, `catalog.product.property.feature.available.field.get`, `catalog.product.property.feature.available.field.list`, `catalog.product.property.feature.available.list`, `catalog.product.property.feature.field.get`, `catalog.product.property.feature.field.list`, `catalog.product.property.feature.get`, `catalog.product.property.feature.list`, `catalog.product.property.field.get`, `catalog.product.property.field.list`, `catalog.product.property.get`, `catalog.product.property.list`, `catalog.product.property.section.field.get`, `catalog.product.property.section.field.list`, `catalog.product.property.section.get`, `catalog.product.property.section.list`, `catalog.product.property.type.field.get`, `catalog.product.property.type.field.list`, `catalog.product.property.type.list`, `catalog.product.service.download`, `catalog.product.service.field.get`, `catalog.product.service.field.list`, `catalog.product.service.get`, `catalog.product.service.getfieldsbyfilter`, `catalog.product.service.list`, `catalog.product.sku.download`, `catalog.product.sku.field.get`, `catalog.product.sku.field.list`, `catalog.product.sku.get`, `catalog.product.sku.getfieldsbyfilter`, `catalog.product.sku.list`, `catalog.product.type.field.get`, `catalog.product.type.field.list`, `catalog.product.type.list`, `catalog.productimage.get`, `catalog.productimage.getfields`, `catalog.productimage.list`, `catalog.productproperty.get`, `catalog.productproperty.getfields`, `catalog.productproperty.list`, `catalog.productpropertyenum.get`, `catalog.productpropertyenum.getfields`, `catalog.productpropertyenum.list`, `catalog.productpropertyfeature.get`, `catalog.productpropertyfeature.getavailablefeaturesbyproperty`, `catalog.productpropertyfeature.getfields`, `catalog.productpropertyfeature.list`, `catalog.productpropertysection.get`, `catalog.productpropertysection.list`, `catalog.ratio.field.get`, `catalog.ratio.field.list`, `catalog.ratio.get`, `catalog.ratio.getfields`, `catalog.ratio.list`, `catalog.roundingrule.field.get`, `catalog.roundingrule.field.list`, `catalog.roundingrule.get`, `catalog.roundingrule.getfields`, `catalog.roundingrule.list`, `catalog.section.field.get`, `catalog.section.field.list`, `catalog.section.get`, `catalog.section.getfields`, `catalog.section.list`, `catalog.store.field.get`, `catalog.store.field.list`, `catalog.store.get`, `catalog.store.getfields`, `catalog.store.list`, `catalog.store.product.field.get`, `catalog.store.product.field.list`, `catalog.store.product.get`, `catalog.store.product.list`, `catalog.storeproduct.get`, `catalog.storeproduct.getfields`, `catalog.storeproduct.list`, `catalog.userfield.document.list`, `catalog.vat.field.get`, `catalog.vat.field.list`, `catalog.vat.get`, `catalog.vat.getfields`, `catalog.vat.list`, `crm.activity.badge.get`, `crm.activity.badge.list`, `crm.activity.binding.list`, `crm.activity.communication.fields`, `crm.activity.configurable.get`, `crm.activity.email.get`, `crm.activity.email.getthread`, `crm.activity.fields`, `crm.activity.get`, `crm.activity.layout.blocks.get`, `crm.activity.list`, `crm.activity.type.list`, `crm.address.fields`, `crm.address.list`, `crm.automatedsolution.field.get`, `crm.automatedsolution.field.list`, `crm.automatedsolution.fields`, `crm.automatedsolution.get`, `crm.automatedsolution.list`, `crm.automation.trigger.list`, `crm.calllist.get`, `crm.calllist.items.get`, `crm.calllist.list`, `crm.calllist.statuslist`, `crm.catalog.fields`, `crm.catalog.get`, `crm.catalog.list`, `crm.category.fields`, `crm.category.get`, `crm.category.list`, `crm.company.activity.call.get`, `crm.company.activity.call.list`, `crm.company.activity.email.get`, `crm.company.activity.email.list`, `crm.company.activity.get`, `crm.company.activity.list`, `crm.company.activity.openline.get`, `crm.company.activity.openline.list`, `crm.company.activity.sms.field.get`, `crm.company.activity.sms.field.list`, `crm.company.activity.sms.get`, `crm.company.activity.sms.list`, `crm.company.address.get`, `crm.company.address.list`, `crm.company.aggregate`, `crm.company.bankrequisite.list`, `crm.company.category.get`, `crm.company.category.list`, `crm.company.contact.fields`, `crm.company.contact.items.get`, `crm.company.detailpagelayout.get`, `crm.company.detailpagelayout.getcommonlayoutid`, `crm.company.detailpagelayout.getcurrent`, `crm.company.detailpagelayout.getpersonallayoutid`, `crm.company.detailpagelayout.list`, `crm.company.details.configuration.get`, `crm.company.field.custom.enum.get`, `crm.company.field.custom.enum.list`, `crm.company.field.custom.get`, `crm.company.field.custom.list`, `crm.company.field.get`, `crm.company.field.list`, `crm.company.field.required.get`, `crm.company.fields`, `crm.company.get`, `crm.company.history.list`, `crm.company.list`, `crm.company.permissions.field.get`, `crm.company.permissions.field.list`, `crm.company.permissions.get`, `crm.company.requisite.address.get`, `crm.company.requisite.address.list`, `crm.company.requisite.bankrequisite.get`, `crm.company.requisite.bankrequisite.list`, `crm.company.requisite.get`, `crm.company.requisite.list`, `crm.company.requisite.preset.get`, `crm.company.requisite.preset.list`, `crm.company.timeline.comment.get`, `crm.company.timeline.comment.list`, `crm.company.userfield.get`, `crm.company.userfield.list`, `crm.contact.activity.call.get`, `crm.contact.activity.call.list`, `crm.contact.activity.email.get`, `crm.contact.activity.email.list`, `crm.contact.activity.get`, `crm.contact.activity.list`, `crm.contact.activity.openline.get`, `crm.contact.activity.openline.list`, `crm.contact.activity.sms.field.get`, `crm.contact.activity.sms.field.list`, `crm.contact.activity.sms.get`, `crm.contact.activity.sms.list`, `crm.contact.address.get`, `crm.contact.address.list`, `crm.contact.aggregate`, `crm.contact.bankrequisite.list`, `crm.contact.category.get`, `crm.contact.category.list`, `crm.contact.company.fields`, `crm.contact.company.items.get`, `crm.contact.detailpagelayout.get`, `crm.contact.detailpagelayout.getcommonlayoutid`, `crm.contact.detailpagelayout.getcurrent`, `crm.contact.detailpagelayout.getpersonallayoutid`, `crm.contact.detailpagelayout.list`, `crm.contact.details.configuration.get`, `crm.contact.field.custom.enum.get`, `crm.contact.field.custom.enum.list`, `crm.contact.field.custom.get`, `crm.contact.field.custom.list`, `crm.contact.field.get`, `crm.contact.field.list`, `crm.contact.field.required.get`, `crm.contact.fields`, `crm.contact.get`, `crm.contact.history.list`, `crm.contact.list`, `crm.contact.permissions.field.get`, `crm.contact.permissions.field.list`, `crm.contact.permissions.get`, `crm.contact.requisite.address.get`, `crm.contact.requisite.address.list`, `crm.contact.requisite.bankrequisite.get`, `crm.contact.requisite.bankrequisite.list`, `crm.contact.requisite.get`, `crm.contact.requisite.list`, `crm.contact.requisite.preset.get`, `crm.contact.requisite.preset.list`, `crm.contact.timeline.comment.get`, `crm.contact.timeline.comment.list`, `crm.contact.userfield.get`, `crm.contact.userfield.list`, `crm.currency.base.get`, `crm.currency.fields`, `crm.currency.get`, `crm.currency.list`, `crm.currency.localizations.fields`, `crm.currency.localizations.get`, `crm.deal.activity.call.get`, `crm.deal.activity.call.list`, `crm.deal.activity.email.get`, `crm.deal.activity.email.list`, `crm.deal.activity.get`, `crm.deal.activity.list`, `crm.deal.activity.openline.get`, `crm.deal.activity.openline.list`, `crm.deal.activity.sms.field.get`, `crm.deal.activity.sms.field.list`, `crm.deal.activity.sms.get`, `crm.deal.activity.sms.list`, `crm.deal.aggregate`, `crm.deal.category.get`, `crm.deal.category.list`, `crm.deal.category.stage.get`, `crm.deal.category.stage.list`, `crm.deal.clientrequisite.get`, `crm.deal.contact.fields`, `crm.deal.contact.items.get`, `crm.deal.detailpagelayout.get`, `crm.deal.detailpagelayout.getcommonlayoutid`, `crm.deal.detailpagelayout.getcurrent`, `crm.deal.detailpagelayout.getpersonallayoutid`, `crm.deal.detailpagelayout.list`, `crm.deal.details.configuration.get`, `crm.deal.field.custom.enum.get`, `crm.deal.field.custom.enum.list`, `crm.deal.field.custom.get`, `crm.deal.field.custom.list`, `crm.deal.field.get`, `crm.deal.field.list`, `crm.deal.field.required.get`, `crm.deal.fields`, `crm.deal.get`, `crm.deal.history.list`, `crm.deal.list`, `crm.deal.mycompanyrequisite.get`, `crm.deal.permissions.field.get`, `crm.deal.permissions.field.list`, `crm.deal.permissions.get`, `crm.deal.productrow.get`, `crm.deal.productrow.getavailableforpayment`, `crm.deal.productrow.list`, `crm.deal.productrows.get`, `crm.deal.recurring.fields`, `crm.deal.recurring.get`, `crm.deal.recurring.list`, `crm.deal.stagehistory.list`, `crm.deal.timeline.comment.get`, `crm.deal.timeline.comment.list`, `crm.deal.userfield.get`, `crm.deal.userfield.list`, `crm.dealcategory.default.get`, `crm.dealcategory.fields`, `crm.dealcategory.get`, `crm.dealcategory.list`, `crm.dealcategory.stage.list`, `crm.dealcategory.status`, `crm.dictionary.activityprovider.get`, `crm.dictionary.activityprovider.list`, `crm.dictionary.addresstype.get`, `crm.dictionary.addresstype.list`, `crm.dictionary.companytype.get`, `crm.dictionary.companytype.list`, `crm.dictionary.contacttype.get`, `crm.dictionary.contacttype.list`, `crm.dictionary.customfieldtype.get`, `crm.dictionary.customfieldtype.list`, `crm.dictionary.dealtype.get`, `crm.dictionary.dealtype.list`, `crm.dictionary.emailtype.get`, `crm.dictionary.emailtype.list`, `crm.dictionary.employees.get`, `crm.dictionary.employees.list`, `crm.dictionary.entitytype.get`, `crm.dictionary.entitytype.list`, `crm.dictionary.honorific.get`, `crm.dictionary.honorific.list`, `crm.dictionary.imtype.get`, `crm.dictionary.imtype.list`, `crm.dictionary.industry.get`, `crm.dictionary.industry.list`, `crm.dictionary.phonetype.get`, `crm.dictionary.phonetype.list`, `crm.dictionary.source.get`, `crm.dictionary.source.list`, `crm.dictionary.stagesemantic.get`, `crm.dictionary.stagesemantic.list`, `crm.dictionary.webtype.get`, `crm.dictionary.webtype.list`, `crm.documentgenerator.document.get`, `crm.documentgenerator.document.getfields`, `crm.documentgenerator.document.list`, `crm.documentgenerator.numerator.get`, `crm.documentgenerator.numerator.list`, `crm.documentgenerator.template.get`, `crm.documentgenerator.template.getfields`, `crm.documentgenerator.template.list`, `crm.duplicate.findbycomm`, `crm.duplicate.volatiletype.fields`, `crm.duplicate.volatiletype.list`, `crm.enum.activitydirection`, `crm.enum.activitynotifytype`, `crm.enum.activitypriority`, `crm.enum.activitystatus`, `crm.enum.activitytype`, `crm.enum.addresstype`, `crm.enum.contenttype`, `crm.enum.fields`, `crm.enum.getorderownertypes`, `crm.enum.ownertype`, `crm.enum.settings.mode`, `crm.form.configuration.field.get`, `crm.form.configuration.field.list`, `crm.form.configuration.get`, `crm.form.embedding.field.get`, `crm.form.embedding.field.list`, `crm.form.embedding.get`, `crm.form.entityfield.field.get`, `crm.form.entityfield.field.list`, `crm.form.entityfield.list`, `crm.form.field.get`, `crm.form.field.list`, `crm.form.get`, `crm.form.list`, `crm.form.openline.field.get`, `crm.form.openline.field.list`, `crm.form.openline.list`, `crm.form.scenario.field.get`, `crm.form.scenario.field.list`, `crm.form.scenario.list`, `crm.form.scenariocategory.field.get`, `crm.form.scenariocategory.field.list`, `crm.form.scenariocategory.list`, `crm.form.sitebutton.field.get`, `crm.form.sitebutton.field.list`, `crm.form.sitebutton.list`, `crm.invoice.fields`, `crm.invoice.get`, `crm.invoice.list`, `crm.invoice.recurring.fields`, `crm.invoice.recurring.get`, `crm.invoice.recurring.list`, `crm.invoice.status.fields`, `crm.invoice.status.get`, `crm.invoice.status.list`, `crm.invoice.userfield.get`, `crm.invoice.userfield.list`, `crm.item.delivery.get`, `crm.item.delivery.list`, `crm.item.details.configuration.get`, `crm.item.fields`, `crm.item.get`, `crm.item.list`, `crm.item.payment.delivery.list`, `crm.item.payment.get`, `crm.item.payment.list`, `crm.item.payment.product.list`, `crm.item.productrow.fields`, `crm.item.productrow.get`, `crm.item.productrow.getavailableforpayment`, `crm.item.productrow.list`, `crm.lead.activity.call.get`, `crm.lead.activity.call.list`, `crm.lead.activity.email.get`, `crm.lead.activity.email.list`, `crm.lead.activity.get`, `crm.lead.activity.list`, `crm.lead.activity.openline.get`, `crm.lead.activity.openline.list`, `crm.lead.activity.sms.field.get`, `crm.lead.activity.sms.field.list`, `crm.lead.activity.sms.get`, `crm.lead.activity.sms.list`, `crm.lead.address.get`, `crm.lead.aggregate`, `crm.lead.contact.fields`, `crm.lead.contact.items.get`, `crm.lead.detailpagelayout.get`, `crm.lead.detailpagelayout.getcommonlayoutid`, `crm.lead.detailpagelayout.getcurrent`, `crm.lead.detailpagelayout.getpersonallayoutid`, `crm.lead.detailpagelayout.list`, `crm.lead.details.configuration.get`, `crm.lead.field.custom.enum.get`, `crm.lead.field.custom.enum.list`, `crm.lead.field.custom.get`, `crm.lead.field.custom.list`, `crm.lead.field.get`, `crm.lead.field.list`, `crm.lead.field.required.get`, `crm.lead.fields`, `crm.lead.get`, `crm.lead.history.list`, `crm.lead.isenabled`, `crm.lead.list`, `crm.lead.permissions.field.get`, `crm.lead.permissions.field.list`, `crm.lead.permissions.get`, `crm.lead.productrow.get`, `crm.lead.productrow.getavailableforpayment`, `crm.lead.productrow.list`, `crm.lead.productrows.get`, `crm.lead.stagehistory.list`, `crm.lead.timeline.comment.get`, `crm.lead.timeline.comment.list`, `crm.lead.userfield.get`, `crm.lead.userfield.list`, `crm.measure.fields`, `crm.measure.get`, `crm.measure.list`, `crm.multifield.fields`, `crm.mycompany.aggregate`, `crm.mycompany.basic.get`, `crm.mycompany.basic.list`, `crm.mycompany.field.get`, `crm.mycompany.field.list`, `crm.mycompany.get`, `crm.mycompany.list`, `crm.mycompany.timeline.comment.get`, `crm.mycompany.timeline.comment.list`, `crm.orderentity.getfields`, `crm.orderentity.list`, `crm.paysystem.fields`, `crm.paysystem.list`, `crm.persontype.fields`, `crm.persontype.list`, `crm.product.fields`, `crm.product.get`, `crm.product.list`, `crm.product.property.enumeration.fields`, `crm.product.property.fields`, `crm.product.property.get`, `crm.product.property.list`, `crm.product.property.settings.fields`, `crm.product.property.types`, `crm.productrow.fields`, `crm.productrow.list`, `crm.productsection.fields`, `crm.productsection.get`, `crm.productsection.list`, `crm.quote.activity.call.get`, `crm.quote.activity.call.list`, `crm.quote.activity.email.get`, `crm.quote.activity.email.list`, `crm.quote.activity.get`, `crm.quote.activity.list`, `crm.quote.activity.openline.get`, `crm.quote.activity.openline.list`, `crm.quote.activity.sms.field.get`, `crm.quote.activity.sms.field.list`, `crm.quote.activity.sms.get`, `crm.quote.activity.sms.list`, `crm.quote.aggregate`, `crm.quote.clientrequisite.get`, `crm.quote.contact.fields`, `crm.quote.contact.items.get`, `crm.quote.detailpagelayout.get`, `crm.quote.detailpagelayout.getcommonlayoutid`, `crm.quote.detailpagelayout.getcurrent`, `crm.quote.detailpagelayout.getpersonallayoutid`, `crm.quote.detailpagelayout.list`, `crm.quote.field.custom.enum.get`, `crm.quote.field.custom.enum.list`, `crm.quote.field.custom.get`, `crm.quote.field.custom.list`, `crm.quote.field.get`, `crm.quote.field.list`, `crm.quote.field.required.get`, `crm.quote.fields`, `crm.quote.get`, `crm.quote.list`, `crm.quote.permissions.field.get`, `crm.quote.permissions.field.list`, `crm.quote.permissions.get`, `crm.quote.productrow.get`, `crm.quote.productrow.getavailableforpayment`, `crm.quote.productrow.list`, `crm.quote.productrows.get`, `crm.quote.stage.get`, `crm.quote.stage.list`, `crm.quote.timeline.comment.get`, `crm.quote.timeline.comment.list`, `crm.quote.userfield.get`, `crm.quote.userfield.list`, `crm.recyclebin.field.get`, `crm.recyclebin.field.list`, `crm.recyclebin.list`, `crm.requisite.bankdetail.fields`, `crm.requisite.bankdetail.get`, `crm.requisite.bankdetail.list`, `crm.requisite.fields`, `crm.requisite.get`, `crm.requisite.link.fields`, `crm.requisite.link.get`, `crm.requisite.link.list`, `crm.requisite.list`, `crm.requisite.preset.countries`, `crm.requisite.preset.field.availabletoadd`, `crm.requisite.preset.field.fields`, `crm.requisite.preset.field.get`, `crm.requisite.preset.field.list`, `crm.requisite.preset.fields`, `crm.requisite.preset.get`, `crm.requisite.preset.list`, `crm.requisite.userfield.get`, `crm.requisite.userfield.list`, `crm.settings.mode.get`, `crm.smartb2edocument.detailpagelayout.get`, `crm.smartb2edocument.detailpagelayout.getcommonlayoutid`, `crm.smartb2edocument.detailpagelayout.getcurrent`, `crm.smartb2edocument.detailpagelayout.getpersonallayoutid`, `crm.smartb2edocument.detailpagelayout.list`, `crm.smartb2edocument.timeline.comment.get`, `crm.smartb2edocument.timeline.comment.list`, `crm.smartdocument.activity.call.get`, `crm.smartdocument.activity.call.list`, `crm.smartdocument.activity.email.get`, `crm.smartdocument.activity.email.list`, `crm.smartdocument.activity.get`, `crm.smartdocument.activity.list`, `crm.smartdocument.activity.openline.get`, `crm.smartdocument.activity.openline.list`, `crm.smartdocument.activity.sms.field.get`, `crm.smartdocument.activity.sms.field.list`, `crm.smartdocument.activity.sms.get`, `crm.smartdocument.activity.sms.list`, `crm.smartdocument.clientrequisite.get`, `crm.smartdocument.detailpagelayout.get`, `crm.smartdocument.detailpagelayout.getcommonlayoutid`, `crm.smartdocument.detailpagelayout.getcurrent`, `crm.smartdocument.detailpagelayout.getpersonallayoutid`, `crm.smartdocument.detailpagelayout.list`, `crm.smartdocument.productrow.get`, `crm.smartdocument.productrow.getavailableforpayment`, `crm.smartdocument.productrow.list`, `crm.smartdocument.timeline.comment.get`, `crm.smartdocument.timeline.comment.list`, `crm.smartinvoice.activity.call.get`, `crm.smartinvoice.activity.call.list`, `crm.smartinvoice.activity.email.get`, `crm.smartinvoice.activity.email.list`, `crm.smartinvoice.activity.get`, `crm.smartinvoice.activity.list`, `crm.smartinvoice.activity.openline.get`, `crm.smartinvoice.activity.openline.list`, `crm.smartinvoice.activity.sms.field.get`, `crm.smartinvoice.activity.sms.field.list`, `crm.smartinvoice.activity.sms.get`, `crm.smartinvoice.activity.sms.list`, `crm.smartinvoice.aggregate`, `crm.smartinvoice.clientrequisite.get`, `crm.smartinvoice.detailpagelayout.get`, `crm.smartinvoice.detailpagelayout.getcommonlayoutid`, `crm.smartinvoice.detailpagelayout.getcurrent`, `crm.smartinvoice.detailpagelayout.getpersonallayoutid`, `crm.smartinvoice.detailpagelayout.list`, `crm.smartinvoice.field.custom.enum.get`, `crm.smartinvoice.field.custom.enum.list`, `crm.smartinvoice.field.custom.get`, `crm.smartinvoice.field.custom.list`, `crm.smartinvoice.field.get`, `crm.smartinvoice.field.list`, `crm.smartinvoice.field.required.get`, `crm.smartinvoice.get`, `crm.smartinvoice.history.list`, `crm.smartinvoice.list`, `crm.smartinvoice.mycompanyrequisite.get`, `crm.smartinvoice.permissions.field.get`, `crm.smartinvoice.permissions.field.list`, `crm.smartinvoice.permissions.get`, `crm.smartinvoice.productrow.get`, `crm.smartinvoice.productrow.getavailableforpayment`, `crm.smartinvoice.productrow.list`, `crm.smartinvoice.stagehistory.list`, `crm.smartinvoice.timeline.comment.get`, `crm.smartinvoice.timeline.comment.list`, `crm.smartprocess.field.get`, `crm.smartprocess.field.list`, `crm.smartprocess.get`, `crm.smartprocess.list`, `crm.stagehistory.list`, `crm.status.entity.items`, `crm.status.entity.types`, `crm.status.fields`, `crm.status.get`, `crm.status.list`, `crm.timeline.bindings.fields`, `crm.timeline.bindings.list`, `crm.timeline.comment.fields`, `crm.timeline.comment.get`, `crm.timeline.comment.list`, `crm.timeline.icon.get`, `crm.timeline.icon.list`, `crm.timeline.layout.blocks.get`, `crm.timeline.logmessage.get`, `crm.timeline.logmessage.list`, `crm.timeline.logo.get`, `crm.timeline.logo.list`, `crm.timeline.note.get`, `crm.type.fields`, `crm.type.get`, `crm.type.getbyentitytypeid`, `crm.type.list`, `crm.userfield.enumeration.fields`, `crm.userfield.fields`, `crm.userfield.settings.fields`, `crm.userfield.types`, `crm.vat.fields`, `crm.vat.get`, `crm.vat.list`, `department.fields`, `department.get`, `disk.attachedobject.get`, `disk.file.get`, `disk.file.getfields`, `disk.file.getversions`, `disk.file.search`, `disk.folder.get`, `disk.folder.getchildren`, `disk.folder.getfields`, `disk.rights.gettasks`, `disk.storage.get`, `disk.storage.getchildren`, `disk.storage.getfields`, `disk.storage.getlist`, `disk.storage.gettypes`, `disk.version.get`, `documentgenerator.document.get`, `documentgenerator.document.getfields`, `documentgenerator.document.list`, `documentgenerator.numerator.get`, `documentgenerator.numerator.list`, `documentgenerator.region.get`, `documentgenerator.region.list`, `documentgenerator.role.get`, `documentgenerator.role.list`, `documentgenerator.template.get`, `documentgenerator.template.getfields`, `documentgenerator.template.list`, `forum.message.field.custom.enum.get`, `forum.message.field.custom.enum.list`, `forum.message.field.custom.get`, `forum.message.field.custom.list`, `humanresources.employee.count`, `humanresources.employee.field.get`, `humanresources.employee.field.list`, `humanresources.employee.multidepartment`, `humanresources.employee.search`, `humanresources.employee.subordinates`, `humanresources.hcmlink.company.list`, `humanresources.hcmlink.company.user.list`, `humanresources.hcmlink.employee.list`, `humanresources.hcmlink.job.status.get`, `humanresources.node.children`, `humanresources.node.communication.list`, `humanresources.node.count`, `humanresources.node.field.get`, `humanresources.node.field.list`, `humanresources.node.get`, `humanresources.node.list`, `humanresources.node.member.field.get`, `humanresources.node.member.field.list`, `humanresources.node.search`, `iblock.element.field.get`, `iblock.element.field.list`, `iblock.element.get`, `iblock.element.list`, `im.chat.get`, `im.chat.user.list`, `im.counters.get`, `im.department.colleagues.list`, `im.department.employees.get`, `im.department.get`, `im.department.managers.get`, `im.dialog.get`, `im.dialog.users.list`, `im.notify.schema.get`, `im.recent.get`, `im.recent.list`, `im.revision.get`, `im.search.chat.list`, `im.search.last.get`, `im.user.status.get`, `imbot.bot.list`, `imbot.chat.get`, `imbot.chat.user.list`, `imbot.dialog.get`, `imbot.v2.bot.get`, `imbot.v2.bot.list`, `imbot.v2.chat.get`, `imbot.v2.chat.message.get`, `imbot.v2.chat.message.getcontext`, `imbot.v2.chat.user.list`, `imbot.v2.command.list`, `imbot.v2.revision.get`, `imconnector.status`, `imopenlines.config.get`, `imopenlines.config.list.get`, `imopenlines.config.path.get`, `imopenlines.crm.chat.get`, `imopenlines.crm.chat.getlastid`, `imopenlines.dialog.get`, `imopenlines.revision.get`, `landing.block.getbyid`, `landing.block.getcontent`, `landing.block.getcontentfromrepository`, `landing.block.getlist`, `landing.block.getmanifest`, `landing.block.getmanifestfile`, `landing.block.getrepository`, `landing.demos.getlist`, `landing.demos.getpagelist`, `landing.demos.getsitelist`, `landing.landing.getadditionalfields`, `landing.landing.getlist`, `landing.landing.getpublicurl`, `landing.repo.getlist`, `landing.repowidget.getlist`, `landing.role.getlist`, `landing.role.getrights`, `landing.role.isenabled`, `landing.site.getadditionalfields`, `landing.site.getfolders`, `landing.site.getgroupbindings`, `landing.site.getlist`, `landing.site.getmenubindings`, `landing.site.getpublicurl`, `landing.site.getrights`, `landing.syspage.get`, `landing.syspage.getspecialpage`, `landing.template.getlandingref`, `landing.template.getlist`, `landing.template.getsiteref`, `lists.element.get`, `lists.element.get.file.url`, `lists.field.get`, `lists.field.type.get`, `lists.get`, `lists.get.iblock.type.id`, `lists.section.get`, `log.blogcomment.get`, `log.blogpost.get`, `mail.mailbox.field.get`, `mail.mailbox.field.list`, `mail.mailbox.get`, `mail.mailbox.list`, `mail.mailbox.senders`, `mail.message.field.get`, `mail.message.field.list`, `mail.message.get`, `mail.message.list`, `mail.recipient.field.get`, `mail.recipient.field.list`, `mail.recipient.listcontacts`, `mail.recipient.listemployees`, `mailservice.fields`, `mailservice.get`, `mailservice.list`, `main.eventlog.field.get`, `main.eventlog.field.list`, `main.eventlog.get`, `main.eventlog.list`, `main.eventlog.tail`, `note.collection.field.get`, `note.collection.field.list`, `note.collection.get`, `note.collection.list`, `note.document.content.get`, `note.document.field.get`, `note.document.field.list`, `note.document.get`, `note.document.list`, `note.document.search.field.get`, `note.document.search.field.list`, `note.document.search.list`, `note.document.tree.field.get`, `note.document.tree.field.list`, `note.document.tree.list`, `note.file.field.get`, `note.file.field.list`, `note.file.get`, `note.file.list`, `profile`, `rpa.fields.getsettings`, `rpa.item.get`, `rpa.item.get.tasks`, `rpa.item.gettasks`, `rpa.item.list`, `rpa.stage.get`, `rpa.stage.listfortype`, `rpa.timeline.listforitem`, `rpa.type.get`, `rpa.type.list`, `sale.basketitem.get`, `sale.basketitem.getfields`, `sale.basketitem.getfieldscatalogproduct`, `sale.basketitem.list`, `sale.basketproperties.get`, `sale.basketproperties.getfields`, `sale.basketproperties.list`, `sale.businessvaluepersondomain.getfields`, `sale.businessvaluepersondomain.list`, `sale.cashbox.list`, `sale.delivery.config.get`, `sale.delivery.extra.service.get`, `sale.delivery.getlist`, `sale.order.get`, `sale.order.getfields`, `sale.order.list`, `sale.payment.get`, `sale.payment.getfields`, `sale.payment.list`, `sale.paymentitembasket.get`, `sale.paymentitembasket.getfields`, `sale.paymentitembasket.list`, `sale.paymentitemshipment.get`, `sale.paymentitemshipment.getfields`, `sale.paymentitemshipment.list`, `sale.paysystem.list`, `sale.paysystem.settings.get`, `sale.paysystem.settings.invoice.get`, `sale.paysystem.settings.payment.get`, `sale.persontype.get`, `sale.persontype.getfields`, `sale.persontype.list`, `sale.property.get`, `sale.property.getfieldsbytype`, `sale.property.list`, `sale.propertygroup.get`, `sale.propertygroup.getfields`, `sale.propertygroup.list`, `sale.propertyrelation.getfields`, `sale.propertyrelation.list`, `sale.propertyvalue.get`, `sale.propertyvalue.getfields`, `sale.propertyvalue.list`, `sale.propertyvariant.get`, `sale.propertyvariant.getfields`, `sale.propertyvariant.list`, `sale.shipment.get`, `sale.shipment.getfields`, `sale.shipment.list`, `sale.shipmentitem.get`, `sale.shipmentitem.getfields`, `sale.shipmentitem.list`, `sale.shipmentproperty.get`, `sale.shipmentproperty.getfieldsbytype`, `sale.shipmentproperty.list`, `sale.shipmentpropertyvalue.get`, `sale.shipmentpropertyvalue.getfields`, `sale.shipmentpropertyvalue.list`, `sale.status.get`, `sale.status.getfields`, `sale.status.lang.list`, `sale.status.list`, `sale.statuslang.getfields`, `sale.statuslang.getlistlangs`, `sale.statuslang.list`, `sale.tradebinding.getfields`, `sale.tradebinding.list`, `sale.tradeplatform.getfields`, `sale.tradeplatform.list`, `server.time`, `sign.b2e.company.provider.list`, `sign.b2e.document.get`, `sign.b2e.legal.field.list`, `sign.b2e.mysafe.tail`, `sign.b2e.personal.tail`, `sign.b2e.template.folder.get`, `sign.b2e.template.folder.tail`, `sign.b2e.template.list`, `socialnetwork.api.workgroup.get`, `socialnetwork.api.workgroup.list`, `sonet_group.feature.access`, `sonet_group.get`, `sonet_group.user.get`, `sonet_group.user.groups`, `stafftrack.checkin.distance.field.get`, `stafftrack.checkin.distance.field.list`, `stafftrack.checkin.distance.get`, `stafftrack.checkin.distance.list`, `stafftrack.checkin.field.get`, `stafftrack.checkin.field.list`, `stafftrack.checkin.list`, `syncconnector.followup.field.get`, `syncconnector.followup.field.list`, `syncconnector.followup.get`, `syncconnector.followup.list`, `task.checklistitem.getmanifest`, `task.checklistitem.isactionallowed`, `task.elapseditem.get`, `task.elapseditem.getlist`, `task.elapseditem.getmanifest`, `task.elapseditem.isactionallowed`, `task.item.getallowedactions`, `task.item.getallowedtaskactionsasstrings`, `task.item.getdata`, `task.item.getdependson`, `task.item.getdescription`, `task.item.getmanifest`, `task.item.isactionallowed`, `task.item.list`, `task.item.userfield.get`, `task.item.userfield.getfields`, `task.item.userfield.getlist`, `task.item.userfield.gettypes`, `task.items.getlist`, `task.logitem.list`, `task.planner.getlist`, `task.stages.canmovetask`, `task.stages.get`, `tasks.api.scrum.backlog.get`, `tasks.api.scrum.backlog.getfields`, `tasks.api.scrum.epic.get`, `tasks.api.scrum.epic.getfields`, `tasks.api.scrum.epic.list`, `tasks.api.scrum.kanban.getfields`, `tasks.api.scrum.kanban.getstages`, `tasks.api.scrum.sprint.get`, `tasks.api.scrum.sprint.getfields`, `tasks.api.scrum.sprint.list`, `tasks.api.scrum.task.get`, `tasks.api.scrum.task.getfields`, `tasks.flow.flow.get`, `tasks.flow.flow.isexists`, `tasks.task.access.field.get`, `tasks.task.access.field.list`, `tasks.task.access.get`, `tasks.task.chat.message.field.get`, `tasks.task.chat.message.field.list`, `tasks.task.counters.get`, `tasks.task.field.get`, `tasks.task.field.list`, `tasks.task.file.field.get`, `tasks.task.file.field.list`, `tasks.task.gantt.link.list`, `tasks.task.get`, `tasks.task.getaccess`, `tasks.task.getfields`, `tasks.task.history.list`, `tasks.task.list`, `tasks.task.result.list`, `tasks.template.access.get`, `tasks.template.checklist.get`, `tasks.template.checklist.list`, `tasks.template.crm.item.list`, `tasks.template.fields`, `tasks.template.file.list`, `tasks.template.get`, `tasks.template.history.count`, `tasks.template.history.list`, `tasks.template.list`, `tasks.template.relation.child.list`, `tasks.template.relation.child.listbyids`, `tasks.template.relation.related.list`, `tasks.template.relation.related.listbyids`, `tasks.template.task.get`, `telephony.externalcall.searchcrmentities`, `telephony.externalline.get`, `timeman.fullreport.comment.field.get`, `timeman.fullreport.comment.field.list`, `timeman.fullreport.comment.list`, `timeman.fullreport.field.get`, `timeman.fullreport.field.list`, `timeman.fullreport.list`, `timeman.networkrange.check`, `timeman.networkrange.get`, `timeman.record.comment.field.get`, `timeman.record.comment.field.list`, `timeman.record.comment.list`, `timeman.record.field.get`, `timeman.record.field.list`, `timeman.record.list`, `timeman.schedule.get`, `timeman.settings`, `timeman.status`, `timeman.timecontrol.reports.get`, `timeman.timecontrol.reports.settings.get`, `timeman.timecontrol.reports.users.get`, `timeman.timecontrol.settings.get`, `user.access`, `user.admin`, `user.current`, `user.fields`, `user.get`, `user.search`, `user.userfield.file.get`, `user.userfield.list`, `userconsent.agreement.list`, `userconsent.agreement.text`, `userfieldconfig.get`, `userfieldconfig.gettypes`, `userfieldconfig.list`, `vote.attachedvote.get`, `vote.attachedvote.getanswervoted`, `vote.attachedvote.getmany`, `vote.attachedvote.getwithvoted`, `voximplant.line.get`, `voximplant.line.outgoing.get`, `voximplant.sip.connector.status`, `voximplant.sip.get`, `voximplant.sip.status`, `voximplant.statistic.get`, `voximplant.tts.voices.get`, `voximplant.url.get`, `voximplant.user.get`.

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
