# Rebuilding Novu on Lunora — Architecture & Gap Analysis

> Scope: what it would take to rebuild [Novu](https://github.com/novuhq/novu) (open-source
> notification infrastructure) on top of the Lunora framework (Cloudflare Workers +
> Durable Objects). This is an analysis/feasibility document, not an implementation.
>
> Date: 2026-06-19

---

## TL;DR

Novu and Lunora solve overlapping problems with very different substrates. Novu is a
NestJS monorepo running **MongoDB + Redis/BullMQ + a separate socket.io WebSocket
service** across six deployable services. Lunora is a **Cloudflare Workers + Durable
Object** framework where durable state, queues, scheduling, durable workflows, and
real-time WebSocket subscriptions are *native primitives*.

The headline finding: **~60–70% of Novu maps cleanly onto primitives Lunora already
ships** — the workflow engine (`@lunora/workflow`), the digest/delay timers
(`@lunora/scheduler`), the real-time inbox (Durable Object hibernated WebSockets +
`@lunora/client` live queries), auth (`@lunora/auth`), email (`@lunora/mail`), rate
limiting (`@lunora/ratelimit`), and the admin UI (`@lunora/studio`). The biggest
single win is the **in-app Inbox**: Novu needs a dedicated `ws` service + socket.io +
Redis pub/sub for it; on Lunora it is just a per-subscriber Durable Object with a live
query, so it largely disappears as infrastructure.

The net-new surface area — the **~30–40% Lunora doesn't have** — is dominated by the
**multi-channel provider layer** (90+ SMS/push/chat/email integrations; Lunora ships
email/Resend only), the **digest aggregation engine** as a first-class primitive, the
**Inbox UI component**, and the **subscriber preference resolution** model.

---

## 1. What Novu Is

Novu is "communication infrastructure": one API to trigger multi-channel notifications
(In-App Inbox, Email, SMS, Push, Chat) driven by **workflows**.

### 1.1 Deployable services (Novu `apps/`)

| Service | Role | Stack |
| --- | --- | --- |
| `api` | REST API: triggers, CRUD for workflows/subscribers/topics/integrations | NestJS |
| `worker` | Consumes BullMQ queues; executes workflow jobs, digest, delay, provider sends | NestJS |
| `ws` | Real-time in-app feed (unseen/unread counts, new messages) | NestJS + socket.io |
| `dashboard` | Admin SPA: workflow editor, activity feed, integrations store | React |
| `webhook` | Ingests provider delivery webhooks (bounces, delivery receipts) | NestJS |
| `inbound-mail` | Inbound email parsing (reply-to-email) | NestJS |

### 1.2 Shared libraries (Novu `libs/`)

- **`dal`** — MongoDB data-access layer (the domain models below).
- **`shared` / `application-generic`** — DTOs, queue service, cache service, workflow
  engine glue.
- **Stateless workflow engine** — pure functions that decide the next step.
- **`@novu/framework`** — code-first workflow SDK (`workflow(...)`, `step.email`,
  `step.digest`, `step.delay`) that the user hosts in *their* app; Novu's worker calls
  it back over an HTTP "Bridge" protocol.
- **`@novu/notification-center` / embed / Inbox** — the embeddable React `<Inbox/>`.
- **Providers** — 90+ adapters (SendGrid, Mailgun, SES, Twilio, Vonage, FCM, APNS,
  Expo, Slack, Discord, MS Teams, …).

### 1.3 Core domain concepts

- **Workflow** — ordered steps; each step is either a **channel step** (in-app, email,
  sms, push, chat) or an **action step** (`delay`, `digest`, `custom`/echo).
- **Subscriber** — a recipient (id, email, phone, deviceTokens, chat handles, locale,
  data). Owns **channel credentials** and **preferences**.
- **Topic** — named group of subscribers for fan-out (pub/sub).
- **Tenant** — multi-tenancy scoping for workflows/content.
- **Integration** — a configured provider instance per channel (the "Integration
  Store"), with a primary provider per channel.
- **Layout** — reusable wrapper (mostly email) around step content.
- **Preferences** — per-subscriber, per-workflow, per-channel opt-in/out, plus a
  `critical` flag that bypasses preferences.
- **Message / Notification / Job** — the execution records (a Notification is one
  trigger; Jobs are the per-step units BullMQ processes; Messages are what was sent).
- **Activity Feed** — observability over notifications/jobs/messages + provider
  responses + retries.
- **Environments** — dev vs production isolation, each with its own API keys.
- **Digest** — aggregates many events for a subscriber within a time window (regular or
  backoff) into one message.

### 1.4 How a trigger flows (Novu)

```
POST /v1/events/trigger  ──►  api  ──► enqueue (BullMQ)
   ──► worker: resolve subscribers/topic ──► create Notification + Jobs
   ──► step engine walks steps:
         delay   → schedule a delayed BullMQ job
         digest  → accumulate in Redis/Mongo, fan back in after window
         channel → pick Integration → render content (Handlebars/Liquid)
                   → call provider → write Message → (in-app) push via ws/socket.io
   ──► webhook app later ingests provider delivery receipts
```

---

## 2. What Lunora Already Gives You

Lunora's primitives line up with Novu's infrastructure surprisingly well. Mapping:

| Novu building block | Lunora equivalent | Status |
| --- | --- | --- |
| BullMQ worker / job queue | Cloudflare Queues via `@lunora/scheduler` (`createQueueConsumer`, `createQueueWorkpool`) | ✅ native |
| Delayed jobs / cron | `@lunora/scheduler` `runAfter`/`runAt` + `SchedulerDO` + Cron triggers | ✅ native |
| Workflow/step engine (durable) | `@lunora/workflow` `defineWorkflow` / `defineStep` / `runStep` over Cloudflare Workflows | ✅ native (durable, retryable, rollback) |
| `ws` socket.io service + Redis pub/sub | Durable Object **hibernated WebSocket subscriptions** + `@lunora/client` live queries | ✅ native — removes a whole service |
| Embeddable `<Inbox/>` data layer | `@lunora/react` `useQuery`/`useSubscription` (and vue/svelte/solid) | ✅ data layer native; ⚠️ UI component net-new |
| MongoDB `dal` | Per-subscriber `ShardDO` SQLite (high-write feed/state) + `@lunora/d1` global tables (config) | ✅ native, different shape |
| Redis cache | DO in-memory + `@lunora/kv` | ✅ native |
| Email providers | `@lunora/mail` (Resend + `provider-transport` + `cloudflare-transport` + inbound) | ⚠️ email only |
| Auth / API keys / orgs | `@lunora/auth` (better-auth: orgs, API keys via plugins, sessions) | ✅ native |
| Rate limiting (per provider) | `@lunora/ratelimit` (token-bucket / windows, sharded, middleware) | ✅ native |
| Activity feed / metrics | `@lunora/analytics` (Analytics Engine) + DO request/function logs | ✅ partial |
| Admin dashboard | `@lunora/studio` (schema/data/logs/advisors) | ⚠️ extend for workflows/activity |
| Code-first workflow SDK + Bridge | Lunora workflows are *already* code-first and server-resident | ✅ native — no Bridge needed |
| AI agent access (Novu MCP) | `@lunora/mcp` | ✅ native |
| Inbound email | `@lunora/mail/inbound` | ✅ partial |

### 2.1 The architectural inversion that matters

Novu's hardest-to-operate piece is **real-time in-app delivery**: a separate `ws`
service, socket.io, and Redis pub/sub to broadcast unseen/unread counts and new
messages to connected clients, plus a polling/socket reconciliation story.

On Lunora this is the *default* behavior of the framework. Model the **Inbox feed as a
per-subscriber Durable Object** (`.shardBy(subscriberId)`); the feed is a live query;
the client (`@lunora/react`'s `useQuery`) gets pushed updates over the DO's hibernated
WebSocket with optimistic updates and an offline queue for free. Unseen/unread counts
are just reactive derived queries. **An entire Novu service collapses into a query.**

Likewise, Novu's worker + BullMQ + the stateless step engine map onto
`@lunora/workflow` (durable execution, retries, step rollback) and `@lunora/scheduler`
(delays, cron, queue workpools) — durability and retry semantics you'd otherwise build
on top of BullMQ are provided by Cloudflare Workflows + DO alarms.

---

## 3. What You Would Have to Build (the gaps)

Ordered roughly by effort/risk.

### 3.1 Multi-channel provider layer — **largest net-new surface**

Lunora ships **email only** (`@lunora/mail`, Resend-first with a generic
`provider-transport`). Novu's value is breadth: ~90 providers across 5 channels.

Build a unified provider abstraction — propose a new package **`@lunora/notify`** (or a
small family: keep `@lunora/mail`, add `@lunora/sms`, `@lunora/push`, `@lunora/chat`) —
with a `ChannelProvider` interface and a per-channel **integration registry** resolving
the active provider for `(environment, channel, tenant)`. Providers are **action-context
only** (they make outbound HTTP, so they can't run in queries/mutations — same
constraint as `@lunora/hyperdrive`/`@lunora/browser`).

Realistic MVP provider set (not all 90):

- **Email**: extend `@lunora/mail` beyond Resend (SES, SendGrid, Postmark) — the
  `provider-transport` seam already exists.
- **SMS**: Twilio, Vonage.
- **Push**: FCM (Android/web), APNS (iOS), Expo.
- **Chat**: Slack, Discord (incoming webhooks first).
- **In-App**: native (DO feed) — no third party.

Also needed alongside providers:

- **Delivery webhook ingestion** (`webhook` app equivalent): a Worker HTTP route per
  provider to record delivery/bounce/open receipts back onto the Message record.
- **Per-provider rate limiting** via `@lunora/ratelimit` and provider error → retry
  classification (`@lunora/workflow`'s `NonRetryableError`).

### 3.2 Digest engine — **first-class primitive, net-new**

`@lunora/workflow` has steps but no digest aggregation. Build a digest primitive:

- A per-`(subscriber, workflow, digestKey)` Durable Object accumulates events; the
  first event arms a `@lunora/scheduler` alarm for the window (regular or backoff);
  on flush it emits the aggregated payload to resume the workflow's downstream channel
  step. Dedup/idempotency keyed by a transaction id.
- Expose as `step.digest(...)` (or a `defineStep` helper) so workflow authors get the
  same ergonomics as Novu's `step.digest`. `step.delay` already maps directly to
  `runAfter`.

### 3.3 In-App Inbox UI component — net-new

The data layer is native (3.0/2.1 above), but Novu ships a polished embeddable
`<Inbox/>` (notification list, read/unread, archive, preferences toggles, real-time
counts, theming). Build an **`@lunora/inbox`** component on top of `@lunora/react`
(headless hooks + a styled default, plus vue/svelte/solid variants). This is UI work,
not infrastructure.

### 3.4 Subscriber preference resolution — net-new logic

Model preferences as schema tables, then implement Novu's resolution order: global →
workflow → channel overrides, with the `critical` bypass. Surfaced in the Inbox and via
a preferences API. Straightforward in `@lunora/server` queries/mutations, but it's
bespoke domain logic.

### 3.5 Content & templating

Novu renders content with Handlebars/Liquid + Layouts + i18n/translations. `@lunora/mail`
uses TSX templates (different, arguably nicer for email). You need:

- A **string-templating** story for SMS/push/chat payloads (variables, conditionals) —
  pick a sandboxed engine (Liquid-compatible recommended for Novu familiarity).
- **Layouts** (reusable wrappers) and **translations/locale** selection per subscriber.

### 3.6 Topics (pub/sub fan-out)

Model a `topics` + `topic_subscribers` relation. Triggering to a topic fans out to N
subscriber DOs. At small scale a single fan-out action is fine; at Novu scale you'd
shard the fan-out (enqueue batches via `@lunora/scheduler` workpools) to avoid a single
hot path.

### 3.7 Multi-environment / API-key / org model

Novu isolates **dev vs production** environments, each with API keys, under an
organization. `@lunora/auth` (better-auth org + API-key plugins) covers identity and
keys; you still model "environment" as a first-class scoping dimension on every
config/data table (use `.shardBy` or a tenant/env column).

### 3.8 Activity feed / observability

`@lunora/analytics` + DO logs cover metrics, but Novu's activity feed is a queryable
join across Notification → Jobs → Messages → provider responses with retry history.
Model these as tables and build the feed view in Studio. Mostly schema + UI.

### 3.9 Studio extensions

Extend `@lunora/studio` (or a dedicated dashboard app) with: workflow editor, activity
feed, integration store, subscriber browser, preferences. Significant frontend effort if
you want Novu's polish.

### 3.10 What you explicitly do **not** need

- The **Bridge/Framework HTTP protocol**: Novu needs it because user workflow code runs
  in the customer's app and Novu's cloud calls back. In Lunora, workflows are *already*
  the customer's server code — `defineWorkflow` runs in-process. The whole remote-bridge
  concept disappears (unless you want to support externally-hosted definitions).
- A separate **WebSocket service**, **Redis**, and most of the **BullMQ** plumbing —
  replaced by DO subscriptions, DO storage, and Cloudflare Queues/Workflows.

---

## 4. Proposed Lunora Architecture

```
Trigger (HTTP action: POST /trigger)              @lunora/runtime worker entry
   │  resolve recipients (subscriber | topic fan-out)
   ▼
defineWorkflow("notify", ...)                      @lunora/workflow (durable run)
   ├─ step.delay   ──────────────►  runAfter / SchedulerDO alarm   @lunora/scheduler
   ├─ step.digest  ──────────────►  Digest DO (accumulate + window flush)   [NEW]
   └─ channel step ─────────────►  resolve Integration (env, channel, tenant)
                                     render content (templating + layout + locale)
                                     ChannelProvider.send()  (action ctx)   [NEW @lunora/notify]
                                       ├─ email → @lunora/mail (Resend/SES/SendGrid)
                                       ├─ sms   → Twilio/Vonage             [NEW]
                                       ├─ push  → FCM/APNS/Expo             [NEW]
                                       ├─ chat  → Slack/Discord             [NEW]
                                       └─ in-app→ append to Subscriber Inbox DO
                                     write Message record + apply preferences/critical
                                     enforce @lunora/ratelimit per provider

Subscriber Inbox DO  (.shardBy(subscriberId), SQLite feed)
   └─ live query  ──► @lunora/client / @lunora/react useQuery   ──►  <Inbox/> [NEW @lunora/inbox]
                       (real-time unseen/unread counts, optimistic read/archive)

Provider delivery webhooks ──► Worker HTTP route ──► update Message status   [NEW]

Config plane (workflows, integrations, layouts, topics, preferences, environments)
   └─ @lunora/d1 global tables (low-latency cross-region reads)

Identity / orgs / API keys / environments   @lunora/auth (better-auth)
Admin UI (workflow editor, activity feed, integration store)   @lunora/studio (extended)
AI agent access   @lunora/mcp
```

**State placement rule of thumb:** high-write, per-recipient state (the inbox feed,
digest accumulators, delivery status) lives in **sharded Durable Objects**; read-mostly
global config (workflow definitions, integration credentials, layouts, topic membership)
lives in **D1** for fast cross-region reads.

---

## 5. Effort Estimate (phased)

| Phase | Deliverable | Mostly reuses | Net-new |
| --- | --- | --- | --- |
| **0. Foundations** | Schema (subscribers, workflows, integrations, messages, jobs, topics, preferences, environments); trigger action; org/env/API-key auth | `@lunora/server`, `@lunora/auth`, `@lunora/d1`, `@lunora/do` | Domain schema + resolution logic |
| **1. Workflow exec** | Trigger → durable workflow; `delay` + channel steps; first email provider end-to-end | `@lunora/workflow`, `@lunora/scheduler`, `@lunora/mail` | Channel-step → provider glue |
| **2. In-app Inbox** | Per-subscriber Inbox DO, live feed, counts, read/archive; headless `@lunora/inbox` + styled default | `@lunora/do`, `@lunora/client`, `@lunora/react` | `@lunora/inbox` UI |
| **3. Providers** | `@lunora/notify` registry; SMS (Twilio), Push (FCM/APNS/Expo), Chat (Slack/Discord); webhook ingestion; per-provider rate limits | `@lunora/ratelimit`, `@lunora/mail` seam | All provider adapters + webhook routes |
| **4. Digest + preferences** | Digest primitive (`step.digest`), preference resolution + `critical`, topics fan-out at scale | `@lunora/scheduler`, `@lunora/workflow` | Digest engine, fan-out sharding |
| **5. Content + dashboard** | Templating/Liquid, layouts, i18n; Studio workflow editor + activity feed + integration store | `@lunora/studio`, `@lunora/analytics` | Templating engine + dashboard UI |

**Heaviest lifts:** the provider matrix (Phase 3) and the dashboard/Studio UX
(Phase 5). **Cheapest big wins:** the Inbox real-time layer (Phase 2) and durable
workflow execution (Phase 1), because Lunora already owns those primitives.

---

## 6. Risks & Open Questions

- **Provider breadth is a long tail.** Novu's moat is 90+ integrations. An MVP needs
  ~8–10; reaching parity is ongoing adapter work, not a one-time build.
- **Workers runtime limits.** Provider SDKs must be Workers-compatible (fetch-based, no
  Node-only TCP). Most modern HTTP-API providers are fine; some legacy SDKs aren't.
- **Digest at scale.** Per-`(subscriber, workflow, digestKey)` DOs are clean but create
  many short-lived DOs; validate alarm/eviction behavior and cost under bursty load.
- **Topic fan-out hot paths.** Large topics must fan out via queue workpools, not a
  single action invocation, to stay within CPU/subrequest limits.
- **Content engine choice.** TSX (current `@lunora/mail`) vs Liquid/Handlebars (Novu
  parity for non-email channels and user-editable templates) — pick deliberately.
- **Externally-hosted workflows.** If you want Novu's "define workflows in your own
  repo, we call back" Bridge model, that's a separate protocol to design; Lunora's
  in-process model is simpler but less decoupled.

---

## 7. Bottom Line

Rebuilding Novu on Lunora is **feasible and a strong architectural fit**. Lunora already
provides — as first-class primitives — the durable workflow engine, the
queue/scheduler/delay layer, the real-time WebSocket inbox (the part hardest to operate
in Novu), auth/orgs/API keys, rate limiting, email, and an admin shell. The real work is
the **multi-channel provider ecosystem**, a **digest aggregation primitive**, the
**Inbox UI component**, **preference resolution**, and a **workflow/activity dashboard**.

A small team could reach a credible MVP (in-app + email + one SMS + one push + delay +
basic digest + a minimal dashboard) on the order of a few phases, with the long tail
being provider breadth and dashboard polish — exactly the areas where Novu has invested
for years.
