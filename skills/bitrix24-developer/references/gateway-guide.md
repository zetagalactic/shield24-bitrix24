# OIA Shield24: agent guide

> How to connect an AI agent or script to an OIA Shield24 edge proxy. Plain Markdown, no login, no JavaScript. Generated from the same data the gateway enforces; the human version is https://oia-shield24.infinitybht.app/legal/features. Site overview: https://oia-shield24.infinitybht.app/llms.txt

You do not have a key yet: the portal administrator creates an endpoint in the OIA Shield24 admin UI and hands you its key (or webhook URL). This guide contains nothing specific to any portal.

## What the gateway is

A drop-in replacement for the Bitrix24 REST URL. Keep the Bitrix24 method names, parameters and response shapes; swap only the base URL and the credential. The gateway holds the Bitrix24 tokens, so you never see or need one, and it paces every call to protect the portal.

## URL shape and authentication

An endpoint runs in exactly one of two modes. Sending the wrong credential style returns `OIA_ERROR_INVALID_CLIENT` (401).

| Mode | URL | Credential |
|---|---|---|
| API key | `https://oia-shield24.infinitybht.app/rest/<method>` | header `Authorization: Bearer oia24_sk_...` |
| Webhook | `https://oia-shield24.infinitybht.app/rest/<alias_id>/<webhook_key>/<method>` | the key is part of the URL |
| Custom hostname (Developer plan and up) | `https://<your-host>/rest/<webhook_key>/<method>` | same two modes, without the alias segment |

Methods are lowercase and dot-separated (`crm.deal.list`). `/rest/api/<method>` reaches REST 3.0. Bodies may be JSON, form-encoded or a query string (bracketed keys such as `filter[STAGE_ID]=NEW` work). Writes (`*.add`, `*.update`) must send `{"fields": {...}}`.

```
curl -X POST "https://oia-shield24.infinitybht.app/rest/crm.deal.list" \
  -H "Authorization: Bearer YOUR_ENDPOINT_KEY" -H "Content-Type: application/json" \
  -d '{"filter":{"STAGE_ID":"NEW"},"select":["ID","TITLE"]}'
```

## Which methods are allowed

Mode: **allowlist**. A call must pass four layers; failing any one returns an error before Bitrix24 sees the request: the app's Bitrix24 scopes, the gateway's reviewed method ledger (a method it does not list is refused), the endpoint's scopes, and the endpoint's include/exclude lists. A refusal with `OIA_ERROR_INSUFFICIENT_SCOPE` means ask the administrator; one with `OIA_ERROR_METHOD_BLOCKED` means it will never work through the gateway.

A refusal is JSON, `{"error": "OIA_ERROR_...", "error_description": "..."}`, with the same code in the `X-OIA-Error-Code` response header. Errors from Bitrix24 itself (for example `QUERY_LIMIT_EXCEEDED`) pass through unchanged. Branch on the code, not the description.

Ask the gateway what this endpoint may do: `app.info`, `feature.get`, `method.get`, `methods`, `placement.get`, `scope`, `userfieldtype.list` are answered by the gateway itself for your endpoint, in Bitrix24's response shapes, and work on every endpoint without any scope (the administrator can switch one off by excluding it). `scope` lists your endpoint's scopes; `methods` lists every method you can call; `method.get` with `name` answers `isAvailable` exactly as the gateway would decide the call; `app.info` answers `{"SCOPE": [...]}` as Bitrix24 does for a webhook. They cannot run inside a batch.

Never available (`OIA_ERROR_METHOD_BLOCKED`, HTTP 403):

- **token-exposure**: The response would carry a Bitrix24 credential or the keys to the app's real-time channels.
  `biconnector.key.*`, `bizprocdesigner.agent.*`, `main.user.history.*`, `pull.application.config.get`, `pull.channel.public.*`, `pull.config.get`, `vibecodeconnector.vibeapikey.issueforbgpt`
- **callback-registration**: The method registers a URL that Bitrix24 will later call with the app's tokens attached (auth, AUTH_ID, REFRESH_ID). A vendor URL there would receive credentials.
  `ai.engine.*`, `biconnector.connector.*`, `bizproc.activity.add`, `bizproc.activity.update`, `bizproc.provider.*`, `bizproc.robot.add`, `bizproc.robot.update`, `imbot.command.register`, `imbot.command.update`, `imbot.register`, `imbot.update`, `imbot.v2.bot.register`, `imbot.v2.bot.update`, `imconnector.register`, `landing.repo.bind`, `landing.repowidget.bind`, `messageservice.sender.add`, `messageservice.sender.update`, `placement.*`, `sale.cashbox.handler.add`, `sale.cashbox.handler.update`, `sale.delivery.handler.add`, `sale.delivery.handler.update`, `sale.paysystem.handler.*`, `userfieldtype.*`, `vibecodeconnector.catalog.item.embedding.*`
- **app-identity**: The method reads or changes OIA Shield24's own record, settings or registrations. Every vendor shares the one app, so these describe or damage the shared app.
  `app.*`, `bizproc.activity.*`, `bizproc.robot.*`, `documentation`, `imbot.app.register`, `imbot.app.unregister`, `imbot.app.update`, `imbot.command.unregister`, `imbot.unregister`, `imbot.v2.bot.unregister`, `imconnector.unregister`, `landing.repo.getappinfo`, `landing.repo.unbind`, `landing.repowidget.getappinfo`, `landing.repowidget.unbind`, `messageservice.sender.*`, `placement.list`, `placement.unbind`, `pull.*`, `rest.*`, `scopes`, `user.option.*`, `userfieldtype.delete`, `vibecodeconnector.*`
- **own-surface**: A surface OIA Shield24 operates itself or shares between tenants: event delivery, the app's storage, queues, real-time channels.
  `disk.storage.getforapp`, `disk.storage.rename`, `entity.*`, `event.*`, `im.v2.event.*`, `imbot.v2.event.get`, `pull.application.event.add`, `pull.watch.extend`, `sale.cashbox.handler.delete`, `sale.cashbox.handler.list`, `sale.delivery.handler.delete`, `sale.delivery.handler.list`, `sale.integration.statistic.provider.delete`, `sale.paysystem.handler.delete`, `sale.paysystem.handler.list`
- **uninspectable**: The gateway cannot yet verify what the call does, so it fails closed. Includes every method the ledger has not yet reviewed.
  `sale.integration.statistic.provider.add`, `sale.integration.statistic.provider.update`, `sign.b2e.provider.*`, any Bitrix24 method not yet in the ledger

Refused on every method (`OIA_ERROR_FORBIDDEN_PARAMETER`, 400): any request key, at any depth and in any letter case, among `access_token`, `accesstoken`, `action_uri`, `application_token`, `applicationtoken`, `auth`, `auth_id`, `authid`, `calculate_url`, `callback`, `callback_url`, `cancel_delivery_request_url`, `check_url`, `client_secret`, `clientsecret`, `create_delivery_request_url`, `event_bot_delete`, `event_command_add`, `event_handler`, `event_message_add`, `event_message_delete`, `event_message_update`, `event_welcome_message`, `handler`, `handlerurl`, `iframe`, `oauthtoken`, `placement_handler`, `print_url`, `refresh_id`, `refresh_token`, `refreshid`, `refreshtoken`, `webhookurl`. Custom fields that merely contain such a word are unaffected; the match is on the whole key.

Removed from every response: `access_token`, `accesstoken`, `application_token`, `applicationtoken`, `auth_id`, `authid`, `client_secret`, `clientsecret`, `oauthtoken`, `refresh_id`, `refresh_token`, `refreshid`, `refreshtoken`, and any live access token that would appear in a URL. Bitrix24 file download links are rewritten to signed gateway links valid for 24 hours; use them as returned, with the same credential (GET only).

Batch: `POST /rest/batch` (REST 2) works when every command would be allowed on its own; one refused command refuses the whole batch (`OIA_ERROR_BATCH_COMMAND_REFUSED`). The REST 3.0 batch (`POST /rest/api/batch`, a JSON array of calls) is checked the same way, call by call. Nested batches, event methods inside a batch, and a REST 3.0 batch of more than 50 calls or with an unknown key are refused. Bitrix24 sets its own cap on commands per batch.

## Events and outbound webhooks

`event.bind`, `event.get`, `event.offline.clear`, `event.offline.error`, `event.offline.get`, `event.offline.list`, `event.test`, `event.unbind`, `events` are answered by the gateway itself, in Bitrix24's response shapes, when the endpoint has the `event` scope. Offline events are served too, from a queue of your own endpoint (never Bitrix24's app-wide one): bind with `event_type=offline` (the endpoint's access user must be a portal administrator), then read with `event.offline.get` (`clear=0` reserves a batch under a `process_id`), and finish with `event.offline.clear` or `event.offline.error`. The queue is filled by the online events our webhook receives after you subscribe, so it cannot recover earlier events; `auth_connector` only separates queues; an empty `process_id` is refused, never delete-all. Any other `event.offline.*` method is blocked.

- Your handler must be a public HTTPS URL of at most 2048 characters, not pointing at OIA Shield24 or the Bitrix24 portal (`OIA_ERROR_INVALID_HANDLER`).
- A new subscription may deliver nothing until the portal administrator approves it in Outbound Events. One endpoint holds at most 50 subscriptions, each counted against the plan's outbound webhook rules (`OIA_ERROR_QUOTA_EXCEEDED` beyond that).
- Deliveries carry Bitrix24's event body with all credentials removed, plus the headers `X-OIA-Event-Id`, `X-OIA-Timestamp`, `X-OIA-Signature` (HMAC-SHA256, `v1=` prefix) and `X-OIA-Signature-V2` (`v2=`, also signs the event id). Verify the signature and de-duplicate on the event id. Failed deliveries are retried and logged.
- `event.test` sends a signed `ONAPPTEST` event to your own `ONAPPTEST` subscriptions only; it is tried once.

## Limits

- Queue: one Bitrix24 call at a time per endpoint, spaced at 60 s divided by the endpoint's requests-per-minute allowance (2 s at 30 RPM, 500 ms at 120 RPM). Up to 40 requests may wait; request 41 is refused at once with `OIA_ERROR_PROXY_QUEUE_FULL` (503). Fast callers are slowed, not rejected; the wait is reported in the `X-OIA-Queue-Time` response header (milliseconds). Keep concurrency low: parallel calls only fill the queue. Use batch for bulk work.
- Over the per-minute allowance: `OIA_ERROR_RATE_LIMIT_EXCEEDED` (429) with `Retry-After`.
- The call to the portal times out after 30 s: 504 `OIA_ERROR_NETWORK_FAILURE`.
- Request bodies: 50 MB on any plan; each endpoint's cap is set by its plan (below).

| | Free | Developer | Enterprise |
|---|---|---|---|
| Endpoints | 2 | 10 | Unlimited |
| Requests per minute | 30 | 120 | 120 |
| Spacing between calls | 2 s | 500 ms | 500 ms |
| Requests per month | 10,000 | 100,000 | 1,000,000 |
| Payload cap per request | 256 KB | 2 MB | Up to the 50 MB ceiling |
| Outbound webhook rules | 5 | 25 | Unlimited |
| Gateway log retention | 7 days | 30 days | 90 days |

## Error codes

Retry only 429, 502, 503 and 504 with backoff. The "Retry" column says what each code needs.

| HTTP | Code | Meaning | Retry |
|---|---|---|---|
| 400 | `OIA_ERROR_INVALID_REQUEST` | The URL is missing the key or the method name, or the request is malformed. Check the URL format. | fix the request or ask the administrator, then retry |
| 400 | `OIA_ERROR_MISSING_METHOD` | No method name in the URL. | fix the request or ask the administrator, then retry |
| 400 | `OIA_ERROR_INVALID_METHOD` | Not a valid lowercase, dot-separated Bitrix24 method name. | fix the request or ask the administrator, then retry |
| 400 | `OIA_ERROR_INVALID_JSON` | The body is not valid JSON or not a JSON object. | fix the request or ask the administrator, then retry |
| 400 | `OIA_ERROR_VALIDATION_FAILED` | The body failed validation, for example a write without its `fields` wrapper. | fix the request or ask the administrator, then retry |
| 400 | `OIA_ERROR_INVALID_HANDLER` | Event subscription: the handler URL is missing or not allowed (it must be a public HTTPS URL, not OIA Shield24 or the portal). | fix the request or ask the administrator, then retry |
| 400 | `ERROR_EVENT_NOT_FOUND` | Event subscription: the event name is unknown. Use a name from the Bitrix24 event list. | fix the request or ask the administrator, then retry |
| 400 | `OIA_ERROR_FORBIDDEN_PARAMETER` | The request contains a guarded key. Remove it; it is refused on every method. | do not retry |
| 415 | `OIA_ERROR_UNSUPPORTED_CONTENT_TYPE` | Send the body as `application/json` or `application/x-www-form-urlencoded`. | fix the request or ask the administrator, then retry |
| 401 | `OIA_ERROR_INVALID_CLIENT` | Key missing, wrong, revoked or expired, or the wrong mode, alias or hostname for this endpoint. | fix the request or ask the administrator, then retry |
| 401 | `OIA_ERROR_INVALID_GRANT` | The endpoint's portal user must re-authorize the app. Tell the portal administrator. | fix the request or ask the administrator, then retry |
| 403 / 503 | `OIA_ERROR_ACCESS_USER_UNVERIFIED` | The endpoint's portal user could not be verified. A 503 is transient: retry shortly. A 403 needs the administrator to fix the endpoint's user. | fix the request or ask the administrator, then retry |
| 402 | `OIA_ERROR_SUBSCRIPTION_INACTIVE` | The portal's subscription is not active. Tell the administrator. | fix the request or ask the administrator, then retry |
| 503 | `OIA_ERROR_LICENSE_UNAVAILABLE` | The portal's subscription could not be checked, so the request was refused. Retry shortly; if it persists, tell the administrator. | retry with backoff |
| 403 | `OIA_ERROR_METHOD_BLOCKED` | Never available through the gateway, or not yet reviewed (allowlist). Do not retry. | do not retry |
| 403 | `OIA_ERROR_INSUFFICIENT_SCOPE` | The endpoint's scopes or method lists do not include this method. Ask the administrator to grant it. | fix the request or ask the administrator, then retry |
| 403 | `OIA_ERROR_BATCH_COMMAND_REFUSED` | One command in a batch was refused, the batch was nested or over 50 calls, or it could not be read. The whole batch is refused. | fix the request or ask the administrator, then retry |
| 403 | `OIA_ERROR_FORBIDDEN_IP` | The caller's IP is not allowed, or is blocked, on this endpoint. | do not retry |
| 403 | `OIA_ERROR_PLAN_FEATURE_RESTRICTED` | The portal plan does not include this feature. | do not retry |
| 403 | `OIA_ERROR_QUOTA_EXCEEDED` | Event subscription: the endpoint holds its maximum subscriptions or the plan's outbound limit is reached. | fix the request or ask the administrator, then retry |
| 403 | `ACCESS_DENIED` | Event subscription: an offline event, or an event.bind with auth_type, was requested and the access user of the endpoint is not a portal administrator. | do not retry |
| 405 | `OIA_ERROR_METHOD_NOT_ALLOWED` | HTTP verb not allowed on this endpoint, or a mutation was sent over GET. | fix the request or ask the administrator, then retry |
| 413 | `OIA_ERROR_PAYLOAD_TOO_LARGE` | The body is over the endpoint's payload cap. Send less data per request. | fix the request or ask the administrator, then retry |
| 429 | `OIA_ERROR_RATE_LIMIT_EXCEEDED` | The endpoint's per-minute allowance is used up. Wait for `Retry-After`. | retry with backoff |
| 429 | `quota_exceeded` | The plan's monthly request volume is used up. Retrying does not help until the portal upgrades or the month rolls over. | do not retry |
| 499 | `OIA_ERROR_CLIENT_CLOSED_REQUEST` | The caller disconnected before the request completed (logged; seldom seen by the caller). | retry with backoff |
| 502 / 504 | `OIA_ERROR_NETWORK_FAILURE` | The portal could not be reached (502) or did not answer within the upstream timeout (504). | retry with backoff |
| 503 | `OIA_ERROR_PROXY_QUEUE_FULL` | The endpoint queue is full. Slow down, keep concurrency low and retry. | retry with backoff |

## Code Sandbox

The Code Sandbox runs a short TypeScript or JavaScript module in an isolated Worker with no network and no secrets. Its only way out is the `bx` client, and every `bx` call goes through the same method ledger, rate limits and endpoint rules as a normal REST call. It is included in the Developer and Enterprise plans and is not available on the Free plan.

POST /sandbox/v1/run with `Authorization: Bearer <endpoint API key>` and a JSON body (`code`, and optionally `language`, `mode` live or dry_run, `timeoutMs`, `maxCalls`, `allowWrites`); GET /sandbox/v1/run/{runId} returns the stored status and logs of a run. It works only on API-key endpoints without a custom hostname, and the `sandbox_mode` of the endpoint must be switched on by the administrator.

- Developer: 100 runs a month; per run at most 50 Bitrix24 calls, 10 writes and a 30 s response deadline; at most 6 run starts a minute per account and 3 per endpoint.
- Enterprise: 1,000 runs a month; per run at most 200 Bitrix24 calls, 50 writes and a 60 s response deadline; at most 30 run starts a minute per account and 10 per endpoint.

Every run is clamped to 200 calls whatever the plan allows. In practice that is a ceiling you will rarely reach: the request rate of the endpoint (120 requests a minute) and the pacing of the gateway hold a run to about 120 Bitrix24 calls, about 60 at the default 30 s deadline.

Methods that move money, send to the outside world, change permissions, start workflows or change the configuration of the app or portal are never run (`OIA_ERROR_SANDBOX_METHOD_SENSITIVE`), also in dry_run and inside a batch. A refused write or delete ends the run.

Too many run starts in a minute is refused with `OIA_ERROR_SANDBOX_RUN_RATE` (429, with `Retry-After`) and is not counted against the monthly quota. If a plan lapses, new runs are refused with `OIA_ERROR_SUBSCRIPTION_INACTIVE` (402) and a run in progress ends at its next `bx` call.

A skill for writing scripts (the `bx` client, the budgets, every error code and worked examples) is at https://oia-shield24.infinitybht.app/agents/code-sandbox/SKILL.md, with the types at https://oia-shield24.infinitybht.app/agents/code-sandbox/bx.d.ts.

## Rules for agents

1. The endpoint credential is your whole identity and cannot be widened by the client. Never ask anyone for a Bitrix24 admin webhook or OAuth token.
2. Do not try to work around a refusal: another method name, encoding or batch wrapper does not change the outcome and is logged.
3. Do not register URLs with Bitrix24 yourself (placements, bots, robots, handlers). Use `event.bind` on the gateway for events.
4. Prefer `select` and `filter` to keep payloads small.
