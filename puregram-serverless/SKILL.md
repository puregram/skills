---
name: puregram-serverless
description: >
  use when building or deploying a puregram v3 bot on telegram's hosted
  serverless runtime (`tgcloud`) with `@puregram/serverless` — `createBot`,
  the `puregram-serverless build` command and its update / endpoint / task
  discovery, mini app endpoints (`tg.endpoint`), background tasks (`tg.task` +
  `tasks.enqueue`), cron schedules in `tgcloud.jsonc`, persistent storage via
  `TelegramKvStorage` (sdk `kv` / `cache`) or `TelegramStorage` + `kvTable`
  (sdk `db`), the typed `sdk` module, and the runtime's limits (no timers, no
  node builtins, at-most-once delivery).
metadata:
  author: starkow
  source: https://github.com/puregram/puregram/tree/v3/packages/serverless
  package: "@puregram/serverless@3"
---

# `@puregram/serverless`

puregram on [telegram serverless](https://core.telegram.org/bots/serverless): telegram hosts and runs your bot's javascript modules, with a database, key-value stores, a task queue and the bot api built in. no token in code, no http listener, no polling. you write a normal puregram bot, default-export it, and `puregram-serverless build` turns it into the `tgcloud/` folder the `tgcloud` CLI deploys

the package is **experimental** and verified on the hosted runtime with `tgcloud` 0.2.0 and 0.3.0

## when to use this skill

- the bot should run on telegram's own infrastructure (BotFather → serverless) instead of a server you operate
- you need mini app endpoints called through `Telegram.WebApp.Serverless.call`
- you need delayed or recurring work (reminders, broadcasts, nightly cleanup) on serverless — there are no timers, so that's tasks and schedules
- you need persistent sessions / caches across invocations (every invocation may be a fresh isolate)

for a classic node deployment (polling, `tg.startWebhook`, framework adapters) use the main `using-puregram` skill instead

## quick start

```sh
npm install @puregram/serverless
npm install --save-dev typescript @tgcloud/cli
```

`src/bot.ts`:

```ts
import { createBot, tasks } from '@puregram/serverless'
import { TelegramKvStorage } from '@puregram/serverless/storage'
import { session } from '@puregram/session'

const tg = createBot().extend(session({
  storage: new TelegramKvStorage({ prefix: 'sessions' })
}))

tg.command('remind', async (message) => {
  await tasks.enqueue('remind', { chatId: message.chat.id }, { delay: 3600 })
  await message.send('ok, in an hour')
})

tg.task<{ chatId: number }>('remind', async ({ chatId }) => {
  await tg.api.sendMessage({ chat_id: chatId, text: 'time to stretch!' })
})

tg.onMessage(message => message.send(message.text ?? 'hello'))

export default tg
```

from the project root (the directory holding `.tgcloud/`):

```sh
npx puregram-serverless build src/bot.ts   # writes tgcloud/
npx tgcloud login                          # serverless CLI token from BotFather, not the bot token
npx tgcloud push                           # deploys modules (+ schedules, + mini app build)
npx tgcloud run handlers/message '{ chat: { id: 1 }, text: "hi" }'
```

`tgcloud run` executes the **local** modules on the platform without publishing. it is a real run: api calls, writes and enqueues take effect

## the build

`puregram-serverless build <entry> [options]` bundles the entry with esbuild and writes:

| output | from |
|---|---|
| `tgcloud/lib/bot.js` | the bundled bot |
| `tgcloud/handlers/<kind>.js` | each top-level update kind the bot subscribes to |
| `tgcloud/endpoints/<name>.js` | each `tg.endpoint(name, …)` |
| `tgcloud/tasks/<name>.js` | each `tg.task(name, …)` |
| `tgcloud/schema.js` | `--schema <path>` |

| option | behavior |
|---|---|
| `--updates auto` | default. evaluates the bundle and reads registered subscriptions; service events (`onNewChatMembers`, …) map to their parent kinds. `none` or a comma list otherwise |
| `--endpoints auto` | default with `--updates auto`, else `none`. comma list accepted |
| `--tasks auto` | default with `--updates auto`, else `none`. comma list accepted |
| `--root <dir>` | project root; output always goes to `<root>/tgcloud/`. defaults to the nearest ancestor with `.tgcloud/` |
| `--schema <path>` | bundle a database schema to `tgcloud/schema.js` |
| `--minify` | smaller bundles. the platform rejects modules over 1 MiB |

the programmatic form is `build({ entry, updates, endpoints, tasks, root, schema, minify })` from `@puregram/serverless/build`

auto discovery **executes your module's top level** in a sandbox where every sdk call (`api`, `db`, `fetch`, `kv`, `cache`, `tasks`) throws. register handlers, endpoints and tasks at module scope; do runtime work inside them. opaque predicates (`tg.onUpdate(update => …)`) can't be inferred: pass `--updates` explicitly

static `node:*` imports fail the build; lazy `await import('node:…')` becomes a stub that throws only when reached. a `.tgcloud.puregram-serverless.json` manifest tracks generated files: hand-written modules are preserved, hand-edited generated files are refused, obsolete generated files are removed

## mini app endpoints

```ts
import { createBot, EndpointError } from '@puregram/serverless'

tg.endpoint('getProfile', async (input, ctx) => {
  const user = ctx.initData.user // already verified by the platform

  if (user === undefined) {
    throw new EndpointError('no user', { code: 'NO_USER' })
  }

  return { id: user.id, name: user.first_name }
})
```

the mini app calls `Telegram.WebApp.Serverless.call('getProfile', input, callback)`. the return value goes back as one JSON response. only `EndpointError` reaches the client with its description and parameters; any other error is a generic internal error. names: letters, digits, `_`, not starting with a digit

## background tasks

```ts
import { createBot, tasks, TaskError } from '@puregram/serverless'

// ctx.task: { name, enqueued_at, run_at, schedule?: { name, time } } — unix seconds
tg.task<{ text: string, cursor?: number }>('broadcast', async ({ text, cursor = 0 }, ctx) => {
  const chats = await nextChats(cursor, 25) // your own query

  for (const chatId of chats) {
    await tg.api.sendMessage({ chat_id: chatId, text })
  }

  if (chats.length > 0) {
    await tasks.enqueue(ctx.task.name, { text, cursor: chats.at(-1) }) // continue in a fresh run
  }
})

await tasks.enqueue('broadcast', { text: 'hi' })                               // as soon as possible
await tasks.enqueue('broadcast', { text: 'hi' }, { delay: 3600 })              // seconds
await tasks.enqueue('broadcast', { text: 'hi' }, { at: message.date + 86400 }) // unix seconds or a Date
```

- `input` is a JSON object (`{}` by default). there is no user in `ctx` — pass ids in `input`
- `delay` and `at` are exclusive. `at: Date.now()` (milliseconds) is refused with `AT_MILLISECONDS`
- at most 24 hours ahead, at most 10 enqueues per run
- the task must be **deployed** before it can be enqueued; otherwise `TaskError` with `type: 'TASK_NOT_FOUND'`. `TaskError` has `.type`, `.description`, `.parameters`
- **at most once**: a throwing task is never retried. no id, no list, no cancel. retry or continue = the task enqueues itself; cancel = a marker in storage the task checks
- a waiting task runs whatever code is deployed when it starts; order isn't guaranteed; it may start late, never early
- the bot starts (plugins install, `getMe` unless `createBot({ bot })`) before the first task in an isolate, so `tg.api` and plugins work inside tasks

try one without the queue: `npx tgcloud run tasks/broadcast '{ chatId: 1 }' --ctx '{ task: { name: "broadcast" } }'`. `npx tgcloud tasks` shows the queue counters and schedules

### schedules

cron schedules are config, not code — the `"schedules"` block of `tgcloud.jsonc` at the project root. the builder never writes it:

```jsonc
{
  "schedules": {
    "morning-digest": { "task": "digest", "cron": "0 6 * * *" },
    "weekly-report": { "task": "digest", "cron": "0 10 * * MON", "input": { "weekly": true } },
    "cleanup": { "task": "cleanup", "cron": "*/15 * * * *", "enabled": false }
  }
}
```

- five fields, **UTC only**, no seconds / `@daily` / time zones. the run gets `ctx.task.schedule = { name, time }`
- a full `tgcloud push` deploys the block as the complete set; `"schedules": {}` removes all; no block = schedules not managed by this project
- a run starts within its minute; a tick is skipped while the previous run is still going; a bot's scheduled runs go one at a time
- "per-user" timing = one frequent schedule that reads who is due from storage

## storage

every invocation may be a fresh isolate, so anything that must survive goes to the platform

### `TelegramKvStorage` — `kv` / `cache`, no schema

```ts
import { cache, createBot } from '@puregram/serverless'
import { TelegramKvStorage } from '@puregram/serverless/storage'

new TelegramKvStorage({ prefix: 'sessions' })                         // kv, kept until deleted
new TelegramKvStorage({ prefix: 'sessions', ttlMs: 86_400_000 })     // sliding expiry
new TelegramKvStorage({ prefix: 'media', store: cache })              // volatile cache
```

| option | default | notes |
|---|---|---|
| `prefix` | required | 1–64 chars of `A–Z a–z 0–9 _ - . : /`; entries live at `<prefix>:<key>` |
| `store` | sdk `kv` | anything with `get` / `set` / `delete` / `compareAndSwap`, e.g. sdk `cache` |
| `ttlMs` | `0` (none) | rounded up to whole seconds, max 30 days. `touch` renews it via `compareAndSwap` |

implements `TtlStorage`, so it plugs into `@puregram/session`, `@puregram/scenes`, `@puregram/rate-limit`, `@puregram/media-cacher`. values follow JSON rules (top-level `undefined` supported). platform limits: keys ≤ 128 chars of that alphabet, values ≤ 64 KB JSON; refusals throw `KvError` / `CacheError` with `.type` (`LIMIT_EXCEEDED`, `INVALID_REQUEST`, `NOT_A_NUMBER`, `RATE_LIMITED`, `UNAVAILABLE`)

`cache` may lose a value at any moment — use it only for data you can recompute (media `file_id`s, api responses). `kv` keeps values until deleted or expired

### atomic counters and locks — sdk `kv` / `cache` directly

storage adapters are last-write-wins. for read-modify-write, call the stores (re-exported from `@puregram/serverless`):

```ts
import { cache, kv } from '@puregram/serverless'

if (!await cache.add('lock:report', 1, { ttl: 30 })) return          // one run at a time
const n = await cache.incr(`flood:${userId}`, 1, { ttl: 60 })         // atomic counter
const { ok } = await kv.compareAndSwap('queue', current, next)       // optimistic update
const { keys, cursor } = await kv.list({ prefix: 'state:', limit: 1000 }) // kv only
```

methods on both: `get`, `getMany` (≤ 100), `set`, `add`, `replace`, `delete`, `incr`, `decr`, `compareAndSwap`; `kv` adds `list`, `entries`, and `{ consistent: true }` reads. `ttl` is in seconds. `{ bigint: true }` returns counters past 2^53 as `BigInt`

### `TelegramStorage` — sdk `db` table

for SQL-queryable state. declare the table in a schema module and build with `--schema schema.js`, then `npx tgcloud migrate`:

```js
// schema.js
import { kvTable } from '@puregram/serverless/schema'

export const sessions = kvTable('sessions')
```

```ts
import { TelegramStorage } from '@puregram/serverless/storage'

new TelegramStorage({ table: 'sessions', ttlMs: 86_400_000, sweepIntervalMs: 60_000 })
```

the `/schema` entry imports only `sdk/db`; keep `/storage` (needs `sdk`) in bot code. constructing storage never creates or migrates tables

## runtime boundaries

- `createBot(options)`, not `Telegram.fromToken`. import factories / `MediaSource` from `puregram/runtime`, keyboards from `puregram/keyboards`
- no `setTimeout` / `setInterval` / `queueMicrotask` / `URL` / `structuredClone` / `AbortController`. "later" = a task
- await everything: promises still running after the handler returns never complete
- a busy invocation dies after ~3 s of CPU (`CPU timer exceeded`); awaiting sdk calls doesn't count
- `tg.download` → `Uint8Array`, `tg.downloadIterable` → async byte iterable. no filesystem downloads, node streams, recurring chat actions, or automatic flood-wait retries (a 429 surfaces as `ApiError` with `retry_after`)
- a handler that throws is **not** retried: the update is lost. no exactly-once guarantee; `update_id: 0` from `tgcloud run` payloads is synthetic
- `createBot({ debug: true })` logs request summaries via `console.debug`; `createBot({ bot })` skips `getMe` per isolate
- `@puregram/flow` waiters and `@puregram/throttler` need timers and process-local state — they don't work here

## exported surface

```ts
import {
  createBot, ServerlessBot,             // the client (TelegramCore subclass)
  EndpointError, TaskError,             // platform error classes, re-exported
  CacheError, KvError,
  tasks, cache, kv                      // platform sdk services, re-exported
  // + everything from 'puregram/runtime'
} from '@puregram/serverless'

import type {
  ServerlessBotOptions, EndpointContext, EndpointHandler,
  TaskContext, TaskHandler, TaskInfo, TaskSchedule, EnqueueOptions,
  KeyValueStore, KvStore, WebAppInitData, WebAppUser, WebAppChat
} from '@puregram/serverless'

import { TelegramKvStorage, TelegramStorage } from '@puregram/serverless/storage'
import { kvTable } from '@puregram/serverless/schema'
import { build } from '@puregram/serverless/build'
```

`ServerlessBot` adds `endpoint(name, handler)`, `task(name, handler)`, `handleUpdate(raw)`, `handleEndpoint(name, input, ctx)`, `handleTask(name, input, ctx)` and `describeSubscriptions()` to the portable core. the package ships `sdk.d.ts`, which types `import … from 'sdk'` (and `sdk/api`, `sdk/db`, `sdk/fetch`, `sdk/cache`, `sdk/kv`, `sdk/tasks`) for code that uses the platform directly

## see also

- main skill: `using-puregram` — handlers, filters, shortcuts, `.extend(plugin)`
- sibling: `puregram-storage` — the `KVStorage<V>` / `TtlStorage<V>` contract both adapters implement
- sibling: `puregram-session` — per-user state on top of `TelegramKvStorage`
- sibling: `telegram-mini-apps` — the frontend side of `WebApp.Serverless.call`
- official docs: [core.telegram.org/bots/serverless](https://core.telegram.org/bots/serverless)
- guide: [puregram.cool/guide/deployment/serverless](https://puregram.cool/guide/deployment/serverless)
- recipe: [`examples/recipes/serverless-bot`](https://github.com/puregram/puregram/tree/v3/examples/recipes/serverless-bot)
