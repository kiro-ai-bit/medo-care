---
hld_id: HLD-MEDO-CARE-001
application: Medo
component: Care
profile: backend-microservice
version: "1.0"
status: approved
author: Devin
approver: Sir Asim
approval_date: 23-11-26 07-32-35 UTC
upstream:
  prd: docs/prd/care/PRD-MEDO-CARE-001.md@1.0
  service_catalog: docs/contracts/service-catalog.md@2026-11-22
  frontend_map: docs/contracts/frontend-map.md@2026-11-22
  feature_list: docs/features/feature-list.md@2026-11-20
  architecture_standard: docs/architecture/MicroservicesApps-Architecture-Standard.md
  quality_baseline: docs/architecture/platform-quality-baseline.md@2026-11-21
  observability: docs/architecture/platform-observability.md@2026-11-21
  scheduled_jobs: docs/architecture/scheduled-jobs.md@2026-11-21
  glossary: GLOSSARY.md@2026-11-21
  locked_decisions: .scratch/medo-backend/issues/01-10 @2026-11-21; .scratch/medo-hld/issues/01-03 @2026-11-22/23
downstream: [LLD, tasks]
lld_readiness: pass
supersedes: none
superseded_by: null
---

# HLD-MEDO-CARE-001: Care Service — Care Links, invites, and link authorization

## 1. Document control header

Care | backend-microservice | PRD-MEDO-CARE-001@1.0 | approved

## 2. Design context and scope

### 2.1 Upstream PRD consumed

`PRD-MEDO-CARE-001@1.0` (status: approved). Sections consumed by reference: §2 goals G-1…G-6 and non-goals NG-1…NG-9; §3 actors; §4 user stories US-CAR-01…10; §5 functional requirements FR-CAR-001…028 grouped 5.1 invite creation & preview, 5.2 accept & decline, 5.3 resend/cancel/re-invite, 5.4 link listing & ending, 5.5 events/deletion/visibility; §6 NFRs NFR-CAR-01…06; §9 data requirements; §10 contract inventory; §7.5 boundary statement. No requirement text is restated here (cite-don't-copy, hld-standard §6.1).

### 2.2 Component place in system

The Care Service owns the Care Link aggregate and the Care Link Invite lifecycle: invite create/preview/accept/decline/resend/cancel/expiry, link listing and either-party end, the synchronous `check-link` authorization answer, the patient active-links inventory, and the five Care events (`service-catalog.md#care-service@2026-11-22`; PRD §7.5). It is the platform's sole authorization substrate for patient-scoped data — every other service asks Care whether a caregiver↔patient link is active rather than storing link state.

It does NOT own: user accounts, profiles, credentials, or the email-match directory data itself (Identity Service — Care only *consumes* `GET /v1/users/{id}`); invite email delivery, feed rows, and push (Notification Service); medicines/catalog/schedules/doses/outcomes (Medicine, Schedule & Dose); Harmony Points/theme (Gamification); API-gateway routing (Caddy). Care stores no link-state copies and performs no caching of its own answers (FR-CAR-023).

### 2.3 Design goals

- DG-CARE-1: Care is the single source of truth for link and invite state; consumers hold no link state — only the caller-side positive check-link cache (~15 s) permitted by ticket 09. [`PRD-MEDO-CARE-001@1.0#G-4`; `service-catalog.md#care-service@2026-11-22`]
- DG-CARE-2: Invite tokens are bearer locators only — hashed at rest, single-use, TTL-bound; accept/decline authority comes from session + email-match, never the token. [FR-CAR-005/008/010/011; catalog conventions]
- DG-CARE-3: Revocation is instant at the source — `check-link` answers from live `care_db` state on every call; ended links are inactive on the very next call (FR-CAR-023). [`.scratch/medo-backend/issues/09-rate-limiting-caching.md@2026-11-21`]
- DG-CARE-4: Every event-emitting write is transactional-outbox wrapped; `CareLinkInviteExpired` fires exactly once per invite via status-transition guard. [`.scratch/medo-backend/issues/07-message-broker-event-transport.md@2026-11-21`; FR-CAR-018]
- DG-CARE-5: Account deletion is safe in both directions — `AccountDeleted` ends all links involving the user and cancels their pending invites atomically-ish per HD-CARE-04; the patient-side deletion block stays Identity's sync call. [FR-CAR-026/027; `service-catalog.md#identity-service@2026-11-22`]
- DG-CARE-6: The service stays stateless at the process level except `care_db` + its directory cache — restart/deploy loses nothing except in-memory rate-limit windows and cache entries (self-healing within TTL). [ticket 09; `scheduled-jobs.md#pattern@2026-11-21`]

### 2.4 Design non-goals

- Invite token format internals, DTO field lists, table/column shapes, route handler structure → LLD.
- Frontend invite-accept screens, invite-link landing route path → Frontend HLD (OQ-HLD-CARE-01).
- Invite email content/templates and Resend delivery → Notification Service HLD.
- Rate-limit numeric tuning beyond locked defaults → LLD config.
- Link-state caching inside Care — rejected by design (FR-CAR-023); consumer caching is their contract.

### 2.5 Inherited locked decisions

- Runtime/framework: Node.js + TypeScript + Fastify + Drizzle ORM (`inherited:.scratch/medo-backend/issues/01-backend-runtime-framework.md@2026-11-20`).
- Deployment/hosting: single AWS EC2 `t3.micro` + Docker Compose; frontend Vercel; `.env` local / SSM Parameter Store prod; Budget alert $25 (`inherited:…/02-deployment-model-hosting.md@2026-11-20`).
- Database: self-hosted Postgres container, six logical DBs with per-service users, `drizzle-kit` migrations; `care_db` + own DB user (`inherited:…/03-database-technology.md@2026-11-21`).
- Object storage: Cloudflare R2 — not used by Care (`inherited:…/04-object-storage-provider.md@2026-11-21`; N/A binding).
- API gateway: Caddy reverse proxy, explicit public-route table, per-service JWT verify, proxy-level CORS (`inherited:…/05-api-gateway-entry-point.md@2026-11-21`).
- Auth token mechanics: user JWTs verified locally via Identity JWKS/static config; internal service JWTs `iss=medo-<caller>`, `aud=medo-care`, 5-min, minted per call, static pubkey config, private keys SSM/`.env` (`inherited:…/06-auth-token-mechanics.md@2026-11-21`).
- Event transport: per-service transactional outbox → publisher → `broker_db.events`; sequential in-order per consumer, `last_event_id` offset, `eventId` dedupe, 5 attempts → `broker_db.dead_letters`; `@medo/eventing` shared package (`inherited:…/07-message-broker-event-transport.md@2026-11-21`).
- Observability: Pino JSON + `X-Request-Id`/`eventId`; per-service `/metrics`, `/health`, `/ready`; Sentry per service (`inherited:…/08-observability.md@2026-11-21`; `platform-observability.md@2026-11-21`).
- Rate limiting & caching: per-service Fastify plugin, in-memory sliding window; public 30/min/IP, auth'd writes 60/min/userId, auth'd reads 300/min/userId, internal exempt; 429 + `Retry-After`; **caller-side** caches Care depends on: Identity directory 60 s TTL + invalidation on `ProfileChanged`/`AccountDeleted`; check-link positive-only ~15 s TTL + invalidation on `CareLinkEnded` (`inherited:…/09-rate-limiting-caching.md@2026-11-21`).
- Notification prefs owned by Notification Service — Care holds no preference state (`inherited:…/10-notification-preferences-scope.md@2026-11-21`).
- Domain: `simmaps.com` — `app.simmaps.com` (Vercel), `api.simmaps.com` (Caddy→EC2), `photos.simmaps.com` (R2) (`inherited:.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22`).
- Deploy mechanism: `medo-infra` repo (`compose.yml` + `Caddyfile` + `deploy.sh`); git-SHA images on GHCR; `deploy.sh` health-gates `/health`+`/ready` ~60 s with auto-rollback to `.last-good` (`inherited:.scratch/medo-hld/issues/02-cicd-deploy-mechanism.md@2026-11-23`).
- Quality/ops baselines: `platform-quality-baseline.md@2026-11-21`, `scheduled-jobs.md@2026-11-21`, `platform-observability.md@2026-11-21`.

## 3. System context

FIG-CARE-01: system context diagram

```mermaid
flowchart LR
    subgraph Users
        P[Patient]
        C[Caregiver]
    end
    FE[Combined Frontend<br/>app.simmaps.com]
    CARE[Care Service]
    ID[Identity Service]
    NOT[Notification Service]
    MED[Medicine Service]
    SCH[Schedule & Dose Service]
    GAM[Gamification Service]
    CADDY[Caddy reverse proxy<br/>api.simmaps.com]
    BROKER[(broker_db.events<br/>+ dead_letters)]

    P --> FE
    C --> FE
    FE -->|public Care REST| CADDY
    CADDY --> CARE
    CARE -->|GET /v1/users/{id}<br/>service JWT aud=medo-identity| ID
    ID -->|AccountDeleted| BROKER
    BROKER -->|poll| CARE
    CARE -->|outbox publish| BROKER
    BROKER -->|poll| NOT
    MED -->|check-link + patients/{id}/links| CARE
    SCH -->|check-link| CARE
    GAM -->|check-link| CARE
    ID -->|patients/{id}/links<br/>deletion check| CARE
    NOT -->|patients/{id}/links<br/>recipient mapping| CARE
```

| Counterparty | Relationship (calls/consumes/publishes/is-called-by) | Contract(s) |
|---|---|---|
| Patient / Caregiver (via Combined Frontend) | is-called-by | All public REST rows §7.1 (invite + link routes) |
| Combined Frontend | calls through Caddy; never calls internal routes | §7.1 public rows; `frontend-map.md#per-screen-service-calls@2026-11-22` Care Links row |
| Caddy reverse proxy | pass-through entry; public-route table | `inherited:ticket-05@2026-11-21` |
| Identity Service | calls (`GET /v1/users/{id}` directory); publishes `AccountDeleted` consumed by Care | §7.2; §8.2 |
| Notification Service | consumes all 5 Care events; calls `GET /v1/care/patients/{id}/links` for recipient mapping | §8.1; §7.1 internal row |
| Medicine / Schedule & Dose / Gamification Services | call `check-link` per patient-scoped request | §7.1 internal rows |
| Identity Service (deletion flow) | calls `GET /v1/care/patients/{id}/links` synchronously, fail-closed | §7.1 internal row |
| `broker_db` event fabric | publishes via own outbox; consumes `AccountDeleted` | §8.1/§8.2; `inherited:ticket-07@2026-11-21` |
| Resend / Web Push / Cloudflare R2 | no direct interaction — delivery + storage owned elsewhere | none (explicit none) |

## 4. Application topology and service boundaries

### 4.1 Deployable unit & entry path

Care runs as the `care` container in the single Docker Compose stack on the AWS EC2 `t3.micro` (region ap-south-1 recommended, confirmed at deploy), alongside the other five services and the shared Postgres container (`inherited:ticket-02@2026-11-20`, `ticket-03@2026-11-21`, `.scratch/medo-hld/issues/02-cicd-deploy-mechanism.md@2026-11-23`). Public traffic enters via `api.simmaps.com` → Caddy → explicit public-route table → `care` (`inherited:ticket-05@2026-11-21`, `.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22`). Service-to-service calls go direct on the Docker network with per-service JWTs. Deploys are manual SSH via `medo-infra` (`deploy.sh` health-gates + rollback) pulling git-SHA images from GHCR.

### 4.2 Boundary statement

Mirroring `service-catalog.md#care-service@2026-11-22` and PRD §7.5: Care solely owns the Care Link aggregate and the Care Link Invite lifecycle — invite creation/preview/accept/decline/resend/cancel/expiry, link listing and ending, the synchronous `check-link` authorization answer, the patient active-links inventory, and the five Care events.

Denied capabilities (explicit): no user accounts, credentials, profiles, or sessions (Identity); no email delivery, feed rows, push subscriptions, or notification preferences (Notification); no medicine/catalog/schedule/dose data (Medicine, Schedule & Dose); no Harmony Points/theme (Gamification); no API-gateway logic (Caddy); no invite-email rendering — `CareLinkInviteCreated` payload carries `inviteLink` for Notification to send verbatim (FR-CAR-003; catalog event table).

### 4.3 Boundary invariants

- Own repository, own logical database `care_db` in the shared Postgres container with own DB user; cross-DB access prohibited — peers are reached only via contracts/events (`inherited:ticket-03@2026-11-21`).
- No shared domain models or schemas with peer services; DTOs at every boundary (`service-catalog.md#conventions@2026-11-22`).
- Four logical layers `Infrastructure / Core / Application / WebAPI` per Architecture Standard; every §5 block carries exactly one primary layer (cross-layer justified inline).
- Read/write flow pattern: writes WebAPI → Application → Core → Infrastructure → `care_db`; reads reverse; event-emitting writes additionally write the outbox row in the same transaction (`inherited:ticket-07@2026-11-21`). Deviations: accept/decline and link-list perform a synchronous Identity directory call before/around local work — recorded as HD-CARE-05/HD-CARE-06.

FIG-CARE-02: topology position

```mermaid
flowchart TB
    subgraph EC2["AWS EC2 t3.micro — Docker Compose"]
        CADDY[Caddy :443<br/>public-route table]
        subgraph SVC["backend services (Docker network)"]
            CARE[Care]
            ID[Identity]
            MED[Medicine]
            SCH[Schedule & Dose]
            NOT[Notification]
            GAM[Gamification]
        end
        PG[(Postgres container<br/>6 logical DBs incl. care_db + broker_db)]
        CARE --- PG
        ID --- PG
        MED --- PG
        SCH --- PG
        NOT --- PG
        GAM --- PG
    end
    FE["Combined Frontend — Vercel<br/>app.simmaps.com"] -->|HTTPS| CADDY
    CADDY -->|public routes only| CARE
    CARE <-.->|service JWTs, direct| ID
    MED <-.->|check-link calls| CARE
    SCH <-.->|check-link calls| CARE
    GAM <-.->|check-link calls| CARE
    ID <-.->|patients/{id}/links| CARE
    NOT <-.->|patients/{id}/links| CARE
    SVC <-.->|broker_db.events poll| PG
```

## 5. Decomposition and internal structure

| Block | Responsibility | Layer | Contracts/events | HD-ref |
|---|---|---|---|---|
| `webapi-public` | HTTP presentation for all 8 public Care routes incl. token-locator preview; user-JWT verification boundary | WebAPI | §7.1 public rows | — |
| `webapi-internal` | HTTP presentation for `check-link` + `patients/{id}/links`; service-JWT gate (`aud=medo-care`) | WebAPI | §7.1 internal rows | — |
| `invite-core` | Invite lifecycle rules: create/duplicate-guard, preview resolve, accept/decline authz (session + email match), resend cap + fresh-cycle, cancel, request-time expiry, single-use token consume | Core | invite routes; publishes `CareLinkInviteCreated`/`Declined`/`Expired`, `CareLinkCreated` | HD-CARE-02/03/05 |
| `link-core` | Care Link rules: create-on-accept, list both directions, either-party end with `endedBy`, live-state `check-link` answer, patient active-links inventory | Core | `GET /v1/care/links`, `POST .../end`, `check-link`, `patients/{id}/links`; publishes `CareLinkCreated`/`CareLinkEnded` | HD-CARE-01/06 |
| `directory-client` | Identity `GET /v1/users/{id}` calls with caller-side 60 s cache + `ProfileChanged`/`AccountDeleted` invalidation; email-match resolution for accept/decline | Infrastructure | §7.2 directory row | — |
| `account-deletion-consumer` | `AccountDeleted` reaction orchestration: end all links involving user + cancel their pending invites + per-link `CareLinkEnded` | Application | consumes `AccountDeleted`; publishes `CareLinkEnded` | HD-CARE-04 |
| `invite-expiry-sweep` | Hourly `:07` scan of pending invites past `expiresAt` → expired transition + `CareLinkInviteExpired` once | Application | §15 | — |
| `persistence` | `care_db` repositories + transactional outbox writes for all five events | Infrastructure | §8.1 published events | — |
| `eventing` | Outbox publisher worker → `broker_db.events`; `AccountDeleted` consumer worker (offset + dedupe) via `@medo/eventing` | Infrastructure | §8.1/§8.2 | — |
| `rate-limit` | Per-route sliding-window limiter plugin (public/auth'd classes) + 429/`Retry-After` | WebAPI | all §7.1 rows | — |

Read/write flow: HTTP requests enter `webapi-*` (Zod DTO validation, rate-limit plugin), delegate to `invite-core`/`link-core` rules via `persistence` repositories; `directory-client` supplies Identity lookups; `invite-expiry-sweep` and `account-deletion-consumer` orchestrate Application-level state transitions; `eventing` drains the outbox and polls `broker_db.events` independently. Cross-layer deviations: synchronous Identity directory calls inside `invite-core`/`link-core` flows (HD-CARE-05/06).

## 6. Data architecture

### 6.1 Owned store & entity inventory

Owned store: `care_db` — sole ownership; never shared, never read by peers (`PRD-MEDO-CARE-001@1.0#9.1`; `inherited:ticket-03@2026-11-21`). Persistence approach: PostgreSQL + Drizzle ORM + `drizzle-kit` migrations at deploy (`inherited:ticket-01/03`). Shape classification at approach level: relational entity set plus transactional outbox table (`inherited:ticket-07@2026-11-21`; uniform platform pattern, no `HD-` needed).

Entity inventory (ownership granularity, lifecycle per PRD §9.1 — cited, not re-derived):

| Entity | Lifecycle class | Notes |
|---|---|---|
| CareLinkInvite (patientId, caregiverEmail, tokenHash, status pending/accepted/declined/expired/cancelled, expiresAt, resend timestamps, createdAt) | create → terminal state (accept/decline/expire/cancel) → retained | token stored SHA-256 hashed only (FR-CAR-005; HD-CARE-02); resend bookkeeping HD-CARE-03 |
| CareLink (patientId, caregiverId, createdAt, endedAt, endedBy) | create (accept) → active → ended (either party or `AccountDeleted`) → retained | ended links invisible to all reads (FR-CAR-021b) |
| Outbox rows (5 event types) | insert same-tx → publish → delete | `@medo/eventing` pattern |
| Directory cache entries (userId → directory DTO) | request-time create → TTL expire → event-invalidate | caller-side obligation per ticket 09; in-process only |

### 6.2 Shared / consumed data

- Consumed (read-only, sync): Identity user directory `{id, displayName, role, email?}` via `GET /v1/users/{id}` — used for invite-preview patient displayName, links-list counterpart displayName, and accept/decline email matching (FR-CAR-006/011/021). Caller-side cached 60 s TTL, invalidated on `ProfileChanged`/`AccountDeleted` (`inherited:ticket-09@2026-11-21`); fail-closed on cache miss + Identity down (§14).
- Shared/community data: none — Care owns no shared entities (PRD §9.3).
- Read-through data owned elsewhere: link parties' profile fields exist only as transient directory lookups — never persisted in `care_db` beyond `userId` pairs.

### 6.3 Consistency & coordination model

- Local transaction ownership: every `care_db` write is one local transaction; event-emitting writes commit the domain change + outbox row atomically (`inherited:ticket-07@2026-11-21`).
- Cross-service workflows (§8.4): accept/decline and link-list resolve counterpart facts via sync Identity directory calls *before* local writes — coordination model per workflow in §8.4 (HD-CARE-05/06). Invite email = event-driven (`CareLinkInviteCreated` → Notification) — Care never calls Resend.
- Event consistency: outbox → publisher → `broker_db.events` → per-consumer sequential poll, `last_event_id` offset, at-least-once + `eventId` dedupe, 5 attempts → `dead_letters` (`inherited:ticket-07@2026-11-21`). Care both publishes (5 events) and consumes (`AccountDeleted`).
- `check-link` consistency: answers read live `care_db` state per call — no cache, no replica; the only staleness window is consumer-side (~15 s positive cache, `inherited:ticket-09`), which is the documented instant-revoke bound.
- Directory-cache consistency: Care's own 60 s directory cache is invalidated by `ProfileChanged`/`AccountDeleted` events — stale displayName/email-match risk bounded by TTL + invalidation events (§14).

### 6.4 Retention & deletion

Per `platform-quality-baseline.md#data-retention@2026-11-21` + `scheduled-jobs.md#care-service@2026-11-21`, Care-owned obligations:

- Active links + pending invites: retained for account lifetime.
- Ended links + terminal invites (accepted/declined/expired/cancelled): retained until either party's `AccountDeleted` — no timed purge job exists in v1 (PRD §9.4; OQ-CAR-04 confirmed).
- `AccountDeleted` consumption: ends every link involving the user + cancels every pending invite where the user is the patient (FR-CAR-026); rows involving the deleted user purged after event publication (NFR-CAR-05).
- Invites addressed to a deleted caregiver's *email* cannot be matched to a userId (invite stores email until accept) — they expire naturally or fail at accept; accepted limitation (PRD §8/§9.4).
- Backups: none in v1 — accepted risk (`platform-quality-baseline.md`).

## 7. External contracts

### 7.1 Exposed contracts

| Contract (verbatim) | Block | Sync/Async | Public/Internal | Authz binding | Idempotent? | Rate-limit class | Catalog ref |
|---|---|---|---|---|---|---|---|
| `POST /v1/care/links/invites` | `invite-core` via `webapi-public` | REST sync | public | Patient session | conflict on duplicate pending/active (FR-CAR-002) | auth'd write 60/min/userId | catalog §Care public REST |
| `GET /v1/care/invites/{token}` | `invite-core` via `webapi-public` | REST sync | public | invite token (locator) + public rate limit | n-a | public 30/min/IP | catalog §Care public REST |
| `POST /v1/care/invites/{token}/accept` | `invite-core` + `link-core` via `webapi-public` | REST sync | public | Caregiver session + email match | token single-use | auth'd write 60/min/userId | catalog §Care public REST |
| `POST /v1/care/invites/{token}/decline` | `invite-core` via `webapi-public` | REST sync | public | Caregiver session + email match | token single-use | auth'd write 60/min/userId | catalog §Care public REST |
| `POST /v1/care/invites/{id}/resend` | `invite-core` via `webapi-public` | REST sync | public | inviting Patient session | cap-enforced; re-publish same event | auth'd write 60/min/userId | catalog §Care public REST |
| `POST /v1/care/invites/{id}/cancel` | `invite-core` via `webapi-public` | REST sync | public | inviting Patient session | yes (terminal state absorbing) | auth'd write 60/min/userId | catalog §Care public REST |
| `GET /v1/care/invites` | `invite-core` via `webapi-public` | REST sync | public | session (caller-scoped pending invites) | n-a | auth'd read 300/min/userId | catalog §Care public REST |
| `GET /v1/care/links` | `link-core` via `webapi-public` | REST sync | public | session (either direction) | n-a | auth'd read 300/min/userId | catalog §Care public REST |
| `POST /v1/care/links/{id}/end` | `link-core` via `webapi-public` | REST sync | public | either-party session | yes (repeat → reject, no dup event) | auth'd write 60/min/userId | catalog §Care public REST |
| `GET /v1/care/check-link?patientId=&caregiverId=` | `link-core` via `webapi-internal` | REST sync | internal | service JWT `aud=medo-care` only | n-a | internal exempt | catalog §Care internal REST |
| `GET /v1/care/patients/{id}/links` | `link-core` via `webapi-internal` | REST sync | internal | service JWT `aud=medo-care` only | n-a | internal exempt | catalog §Care internal REST |

Rate-limit classes per `inherited:ticket-09@2026-11-21` defaults. Session-authenticated routes keyed by `userId` (`sub` claim); the preview route is the only public-unauthenticated Care route (invite token = locator, FR-CAR-008). Business rules (resend cap 3/rolling-24h, single-use tokens) are PRD-locked and stack on top of the auth'd-write class.

### 7.2 Consumed contracts

| Contract (verbatim) | Provider | Sync/Async | Public/Internal | Cache/staleness binding | Failure ref (§14) | Catalog ref |
|---|---|---|---|---|---|---|
| `GET /v1/users/{id}` | Identity Service | sync REST | internal | 60 s caller-side TTL + `ProfileChanged`/`AccountDeleted` invalidation (`inherited:ticket-09`) | §14 row ID-DIRECTORY | catalog §Identity internal REST |

### 7.3 Contract realization notes (backend profile §4.3/§4.5)

- Route groups: `webapi-public` hosts all 8 public Care routes (invite token-in-path for token-scoped routes, invite-id-in-path for patient-managed routes); `webapi-internal` hosts `check-link` + `patients/{id}/links`.
- Shared aggregates: CareLinkInvite underlies all invite routes; CareLink underlies link list/end/check-link/inventory — one aggregate each, multiple route groups.
- Thin proxies: none — every route executes Core rules against `care_db`; `check-link`/`patients/{id}/links` are direct live-state reads (no cache, FR-CAR-023).
- Sync fan-out to peers: `invite-core`/`link-core` call Identity `GET /v1/users/{id}` for displayName/email-match resolution (timeout/retry/fail-mode per §14; cache absorbs repeats). Accept performs the email-match check *before* the local tx (HD-CARE-05).
- Internal surface: `check-link` + `patients/{id}/links` only; callee-side expectation `iss=medo-<caller>`, `aud=medo-care`, 5-min token (`inherited:ticket-06@2026-11-21`); unreachable via Caddy public table AND independently service-JWT gated (`inherited:ticket-05@2026-11-21` Q4). Callers: all five peer services (`check-link`), Identity deletion flow + Notification recipient mapping (`patients/{id}/links`).
- Caller-side caching obligations: Care *is* the provider of the check-link positive-only ~15 s cache contract — consumers own the cache and its `CareLinkEnded` invalidation (`inherited:ticket-09@2026-11-21`). Care's own obligation is the Identity directory cache described in §6.2.

## 8. Integration events and workflows

### 8.1 Published events

All five events are produced by `persistence` outbox writes inside the same transaction as their triggering domain write; `eventing` publishes via `@medo/eventing`. Ordering within Care's stream: events are independent — no ordering guarantee is offered or required; consumers must tolerate any order (PRD §10.3). Dedup: at-least-once delivery; consumers dedupe on `eventId`.

| Event (verbatim) | Block | Trigger | Consumers | Ordering/dedup notes |
|---|---|---|---|---|
| `CareLinkInviteCreated` | `invite-core`/`persistence` | invite create commit; each `resend` (same `inviteId`/`inviteLink`) | Notification (invite email) | independent; `{inviteId, patientId, caregiverEmail, inviteLink, expiresAt}` |
| `CareLinkInviteDeclined` | `invite-core`/`persistence` | decline commit | Notification | independent; `{inviteId, patientId, caregiverId}` |
| `CareLinkInviteExpired` | `invite-core`/`invite-expiry-sweep`/`persistence` | expiry transition — request-time evaluation or sweep; exactly once via status guard | Notification | independent; `{inviteId, patientId}` |
| `CareLinkCreated` | `invite-core`+`link-core`/`persistence` | accept commit (invite→accepted + link create, one tx) | Notification | independent; `{linkId, patientId, caregiverId}` |
| `CareLinkEnded` | `link-core`/`account-deletion-consumer`/`persistence` | link end commit — either-party `POST .../end` or `AccountDeleted` fan-in (one per link) | Notification | independent; `{linkId, patientId, caregiverId, endedBy}` |

### 8.2 Consumed events

| Event (verbatim) | Producer | Required reaction | Idempotent-consumer statement | Failure path |
|---|---|---|---|---|
| `AccountDeleted` | Identity | End every Care Link involving the user (either direction) + cancel every pending invite where the user is the patient; publish `CareLinkEnded` per ended link (HD-CARE-04) | Terminal-state guards: already-ended links/invites produce no new events; `eventId` dedupe on redelivery | 5 attempts → `broker_db.dead_letters`; manual replay |

### 8.3 Explicit none-statements

- Consumes exactly one event: `AccountDeleted` (§8.2). No other event subscriptions.
- Publishes exactly the five catalog events; `CareLinkInviteCreated` re-publishes on resend per catalog/PRD FR-CAR-015 — no additional event types.
- Cancel emits no event by design (silent per Map 1 ticket 07 / PRD FR-CAR-016); accept emits `CareLinkCreated` only (no separate `InviteAccepted` — catalog).

### 8.4 Cross-service workflows

| Workflow | FIG | Coordination model per hop | Failure semantics |
|---|---|---|---|
| Invite creation → email delivery | FIG-CARE-04-1 | `POST /v1/care/links/invites` → local tx (invite + `CareLinkInviteCreated` outbox) → `broker_db.events` → Notification → Resend | Outbox retry → `dead_letters` after 5 attempts; invite committed even if Notification down (PRD Appendix A) |
| Invite accept → link active | FIG-CARE-04-2 | caregiver session → sync `GET /v1/users/{id}` email-match (pre-tx) → local tx (invite accepted + link + `CareLinkCreated` outbox) → consumers invalidate check-link cache on `CareLinkEnded` only — new links need no invalidation (positive cache miss = fresh check) | Directory down on cache miss → fail-closed 503 retryable (§14); wrong email/role/token → reject, no state change |
| Link end → instant revoke | FIG-CARE-04-3 | either-party `POST /v1/care/links/{id}/end` → local tx (link ended + `endedBy` + `CareLinkEnded` outbox) → `broker_db.events` → Notification feed; consumers drop positive check-link cache entries | Repeat end → reject, no dup event; outbox guarantees event delivery; ≤15 s consumer-cache grace is the documented bound |
| Account deletion cascade (inbound) | FIG-CARE-04-4 | Identity `AccountDeleted` → Care consumer → per HD-CARE-04: end all links + cancel pending invites + `CareLinkEnded` per link (outbox same tx) → Notification feed/banner for surviving party | Consumer retry → `dead_letters`; idempotent re-run via terminal-state guards; race-safe vs Identity's pre-delete links check (Identity HLD HD-ID-06) |
| Authorization read (check-link) | FIG-CARE-04-5 | any peer service → `GET /v1/care/check-link` (service JWT) → live `care_db` read → active/inactive; `patients/{id}/links` same pattern for Identity/Notification | Care 503 → callers fail-closed deny per baseline authz row; 15 s positive cache absorbs blips caller-side |

FIG-CARE-04-1: invite creation → email delivery

```mermaid
sequenceDiagram
    participant P as Patient (frontend)
    participant CARE as Care Service
    participant OB as care_db outbox
    participant BR as broker_db.events
    participant N as Notification
    participant R as Resend
    P->>CARE: POST /v1/care/links/invites {caregiverEmail}
    CARE->>CARE: create CareLinkInvite (pending, 7d, hashed token) — duplicate guard
    CARE->>OB: CareLinkInviteCreated outbox row (same tx)
    OB->>BR: publisher worker
    BR->>N: poll → compose + send invite email (inviteLink verbatim)
    N->>R: send email (10s, 2 retries, fail-open)
```

FIG-CARE-04-2: invite accept → link active

```mermaid
sequenceDiagram
    participant U as Caregiver (frontend)
    participant CARE as Care Service
    participant ID as Identity Service
    participant OB as care_db outbox
    participant BR as broker_db.events
    participant N as Notification
    U->>CARE: POST /v1/care/invites/{token}/accept (session JWT)
    CARE->>CARE: resolve token → invite (pending, unexpired, unused)
    CARE->>ID: GET /v1/users/{id} (service JWT aud=medo-identity; 60s caller cache)
    ID-->>CARE: {id, displayName, role, email}
    CARE->>CARE: verify role=Caregiver + email == caregiverEmail + patient exists
    CARE->>CARE: local tx: invite→accepted + CareLink create + CareLinkCreated outbox
    OB->>BR: publisher worker
    BR->>N: poll → feed rows + link notifications
```

FIG-CARE-04-3: link end → instant revoke

```mermaid
sequenceDiagram
    participant U as Patient or Caregiver (frontend)
    participant CARE as Care Service
    participant OB as care_db outbox
    participant BR as broker_db.events
    participant N as Notification
    participant S as Peer services (MED/SCH/GAM)
    U->>CARE: POST /v1/care/links/{id}/end (session JWT, either party)
    CARE->>CARE: verify caller is party; local tx: link→ended + endedBy + CareLinkEnded outbox
    CARE-->>U: 200 — check-link now answers inactive
    OB->>BR: publisher worker
    BR->>N: poll → feed row + "link ended" banner data
    BR->>S: CareLinkEnded → drop positive check-link cache entries (≤15s TTL bound)
```

FIG-CARE-04-4: account deletion cascade (inbound)

```mermaid
sequenceDiagram
    participant ID as Identity Service
    participant BR as broker_db.events
    participant CARE as Care Service
    participant OB as care_db outbox
    participant N as Notification
    ID->>BR: AccountDeleted {userId} (same tx as account purge)
    BR->>CARE: sequential poll, last_event_id offset
    CARE->>CARE: find links where user is patient or caregiver; find pending invites where user is patient
    CARE->>CARE: local tx: end each link (endedBy=deleted userId) + cancel invites + CareLinkEnded outbox per link
    OB->>BR: publisher worker
    BR->>N: poll → CareLinkEnded per link → feed/banner for surviving party
```

FIG-CARE-04-5: authorization read (check-link)

```mermaid
sequenceDiagram
    participant S as Peer service (MED/SCH/GAM/ID/NOT)
    participant CARE as Care Service
    participant DB as care_db
    S->>CARE: GET /v1/care/check-link?patientId=&caregiverId= (service JWT aud=medo-care)
    CARE->>DB: live read — active CareLink row?
    DB-->>CARE: row or none
    CARE-->>S: active | inactive
    Note over S,CARE: callers cache positive answers ~15s; negatives never cached
```

## 9. Frontend contract surface

| frontend-map row | Screen/module | Contract IDs used | Sync pattern | Offline classification |
|---|---|---|---|---|
| Care Links management (invites, links, end) | Care Links management screen | `POST /v1/care/links/invites`, `GET /v1/care/invites/{token}`, `POST /v1/care/invites/{token}/accept`, `POST /v1/care/invites/{token}/decline`, `POST /v1/care/invites/{id}/resend`, `POST /v1/care/invites/{id}/cancel`, `GET /v1/care/invites`, `GET /v1/care/links`, `POST /v1/care/links/{id}/end` | user-driven sequential actions + list refresh after mutation; invite preview is a standalone public page (token in path) | API-only — Care Links are explicitly never Dexie-cached (`frontend-map.md#dexie-offline-sync-contract@2026-11-22`); invite preview works unauthenticated online-only |

`patientId` rule binding: for Patient accounts `patientId` = Identity `userId`; Care stores `patientId`/`caregiverId` as Identity `userId` pairs and never sees a separate Patient entity. For Caregiver accounts the frontend obtains `patientId` choices from `GET /v1/care/links` (counterpart `userId` where the caller is caregiver) — Care's response DTO is the source of that mapping (`frontend-map.md` conventions). Offline implications: no Care contract is Dexie-cached and no Care write enqueues to the write-queue (write-queue carries dose outcomes only); invite accept/decline and link end are online-only actions — consistent with the offline contract (no offline requirement exists).

## 10. Cross-cutting concerns

### 10.1 Authentication & authorization summary

Two trust domains (`inherited:ticket-06@2026-11-21`):

- **User JWTs** — issued by Identity, verified locally via JWKS/static config. Session-scoped Care routes (`links/invites` create/resend/cancel, `invites` list, `links` list/end, accept/decline) require a valid access JWT; role + party checks are server-side (FR-CAR-010/017/022).
- **Service JWTs** — internal routes require `aud=medo-care`, 5-min token minted per call; user tokens and anonymous calls rejected (FR-CAR-025).

Authz level per contract is stated in §7.1; the distinctive Care rule: accept/decline authorize on **session + account-email match** resolved via Identity directory at request time — the invite token is a locator, never authority (catalog conventions; FR-CAR-011). `check-link` itself performs no authz delegation — it *is* the authz answer other services consume.

### 10.2 Observability binding

Per `platform-observability.md@2026-11-21` with Care deltas:

- Logs: Pino JSON, `service=care`, `requestId`/`eventId` correlation; never log invite tokens, `inviteLink` values, or `caregiverEmail` beyond what the event contract requires.
- `GET /metrics` (service-JWT gated, internal): fixed RED set + Care counters — invites created/accepted/declined/expired/cancelled/resend-rejected, links created/ended, check-link calls + active/inactive split, `invite-expiry-sweep` run success/fail, `AccountDeleted` consumer processed/failed, outbox backlog, `broker_db` lag, `dead_letters` count (PRD NFR-CAR-06).
- Sentry project: `medo-care` (DSN via env/SSM).
- `GET /health` public liveness; `GET /ready` internal readiness — dependency checks: own `care_db` ping + `broker_db` ping (publisher + `AccountDeleted` consumer dependency). Deps named: `care_db`, `broker_db`.

### 10.3 Resilience binding

Care's dependency rows from `platform-quality-baseline.md#resilience-defaults@2026-11-21`:

| Dependency | Binding |
|---|---|
| Own Postgres (`care_db`) | 5 s fast-fail → 503; cited, no delta |
| Identity `GET /v1/users/{id}` (internal REST row) | 3 s timeout + 1 retry/200 ms → fail-closed on cache miss (required DTO/authz fields — no fail-open path, PRD §10.2); 60 s caller cache is the buffer; cited |
| `broker_db` event transport (publisher + consumer) | outbox retry built into `@medo/eventing`; 5 attempts → `dead_letters`; cited |
| Resend / Web Push / R2 | N/A — Care has no direct external provider calls (delivery owned by Notification; stated PRD §11.1) |

### 10.4 Rate limiting & caching

Per `inherited:ticket-09@2026-11-21`: per-service Fastify plugin, in-memory sliding window; defaults public 30/min/IP (invite preview only), auth'd writes 60/min/userId, auth'd reads 300/min/userId, internal exempt, 429 + `Retry-After`. Care deltas: none numeric — business rules stack on top (resend cap 3/rolling-24h is PRD-locked invite state, not a rate-limit counter; single-use token consume is a state transition). Caches: Care owns the **Identity directory caller-side cache** (60 s TTL + `ProfileChanged`/`AccountDeleted` invalidation via shared hook — `inherited:ticket-09`); Care stores **no** check-link cache of its own (FR-CAR-023) and no other caches.

### 10.5 Error handling & input protection

Standard JSON error body platform-wide; `Retry-After` on 429; fail-cleanly rule (clear 4xx/5xx, never crash/hang; degrade where cheap; no silent data loss) per `platform-quality-baseline.md#availability`. DTO-at-boundary with Zod validation at `webapi-*` (`inherited:ticket-01@2026-11-20` libs). Enumeration posture: uniform dead-token response on invite preview/accept/decline (FR-CAR-007 — unknown/expired/accepted/declined/cancelled/malformed all return the same not-found-class shape); conflict responses on duplicate invite/link states (FR-CAR-002).

### 10.6 Sensitive-data handling

PII: `caregiverEmail` on invites; counterpart displayNames resolved transiently via directory (PRD §9.5). Invite tokens = bearer locators: stored SHA-256 hashed (HD-CARE-02), single-use, 7-day TTL; raw value exists only inside `inviteLink` in the `CareLinkInviteCreated` payload and the emailed link — never in logs, metrics labels, or other events. `userId` pairs on links are the authorization substrate — exposed only within caller-scoped link lists and internal contracts, never publicly enumerable. Event payloads carry minimal fields only per catalog conventions — the minimal-change rule doubles as data minimization. No secrets beyond service private key + DB credentials (SSM/`.env`).

## 11. Security architecture

### 11.1 Trust boundaries

| Boundary | Mechanism | Binding |
|---|---|---|
| Internet → Caddy → Care (public routes) | explicit public-route table only; unlisted = 404; user JWT verified per-service | `inherited:ticket-05@2026-11-21` |
| Service → Care internal routes | service JWT `aud=medo-care`, independently gated (defense in depth behind route table) | `inherited:ticket-05/06` |
| Frontend → API | `Authorization: Bearer` access JWT; refresh cookie `HttpOnly; Secure; SameSite=Lax; Path=/v1/auth`, host-only on `api.simmaps.com`, set by Identity via proxy | `inherited:ticket-05@2026-11-21`; `.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22` |
| CORS | terminated once at Caddy; exact-origin allowlist + `Allow-Credentials`; no wildcard+credentials | `inherited:ticket-05@2026-11-21` |
| Care → Identity directory | service JWT `aud=medo-identity`, minted per call | `inherited:ticket-06@2026-11-21` |
| Invite token surface | locator-only: preview reveals displayName + expiry; accept/decline require session + email match; uniform dead-token response | FR-CAR-005/007/008/010/011 |

### 11.2 Token lifecycle binding

Care is stateless-verify only — it owns no session store (`inherited:ticket-06@2026-11-21`):

- User access JWTs: 25-min stateless, verified via Identity JWKS/static config; revocation lag ≤25 min accepted platform-wide.
- Invite tokens (Care-owned credential class): opaque random, SHA-256 hashed at rest (HD-CARE-02), single-use, 7-day TTL, dead on any terminal transition (FR-CAR-014); raw value only in `inviteLink`.
- Refresh/session lifecycle: entirely Identity-owned — Care has no obligation beyond rejecting expired/invalid access JWTs.
- `endedBy` attribution on `CareLinkEnded` records which party ended the link; deletion-driven ends attribute to the deleted `userId` (HD-CARE-04 — resolves OQ-CAR-03).

### 11.3 Data exposure analysis

- Invite preview DTO: patient displayName + expiresAt only — no other user fields (FR-CAR-006); the sole token-authorized surface.
- `GET /v1/care/links` returns only caller-scoped links with counterpart displayName — ended links absent (FR-CAR-021b).
- Internal DTOs: `check-link` returns active status only; `patients/{id}/links` returns active linkId+caregiverId pairs — minimal payloads per catalog.
- `inviteLink` is a bearer locator carried in `CareLinkInviteCreated` → Notification → email; it must never appear in logs or other events.
- Signed-URL photo flow: N/A — Care stores no photos.
- PII classes: `caregiverEmail` + `userId` pairs at rest in `care_db`; displayNames transient via directory cache.

### 11.4 Abuse controls

| Control | Binding |
|---|---|
| Public rate limit 30/min/IP on invite preview | `inherited:ticket-09@2026-11-21` |
| Auth'd write 60/min/userId on invite/link mutations | `inherited:ticket-09@2026-11-21` |
| Auth'd read 300/min/userId on list routes | `inherited:ticket-09@2026-11-21` |
| Internal routes exempt from rate limits, service-JWT gated | `inherited:ticket-09` + `ticket-05` |
| Invite token single-use + 7-day TTL + hashed storage | FR-CAR-005/014; HD-CARE-02 |
| Uniform dead-token response (no state enumeration) | FR-CAR-007 |
| Email-match authz on accept/decline (token ≠ authority) | FR-CAR-010/011; HD-CARE-05 |
| Resend cap 3 per rolling 24 h per invite | FR-CAR-015; HD-CARE-03 |
| Role/party checks server-side on every mutation | FR-CAR-010/017/022 |

No new security choice beyond HD records — nothing flagged for approval.

## 12. Deployment topology and assumptions

### 12.1 Runtime & platform binding

Node.js + TypeScript + Fastify + Drizzle (`inherited:ticket-01@2026-11-20`); `care` container in the shared Docker Compose stack on AWS EC2 `t3.micro` (ap-south-1 recommended) with five peer services + one Postgres container hosting `care_db` among six logical DBs (`inherited:ticket-02/03@2026-11-20/21`). Frontend on Vercel at `app.simmaps.com` (`inherited:.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22`).

### 12.2 Entry path & network position

`app.simmaps.com` (browser) → `api.simmaps.com` → Caddy public-route table → `care` container. Internal `check-link` + `patients/{id}/links` are not in the public table (404 at edge) and are independently service-JWT gated. Peers reach Care directly on the Docker network; events flow via `broker_db` tables in the same Postgres container (`inherited:ticket-05/07`).

### 12.3 Environments & secrets

Local Docker Compose dev + single AWS prod; no staging (`inherited:ticket-02@2026-11-20`). Secrets: `.env` local / SSM Parameter Store prod via instance IAM role — Care's secrets: service private key (for calling Identity + verifying caller service JWTs' counterparties are verified against static pubkey config), DB credentials, Sentry DSN (`inherited:ticket-02/06/08`). `inviteLink` base URL is env config on the Notification side — Care emits the token-bearing link; base host resolved by domain ticket (`inherited:.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22`).

### 12.4 Resource & scaling assumptions

Single instance per service; RAM footprint class small (Fastify service + one embedded node-cron job; no media/CPU-heavy work). In-memory rate-limit windows and the 60 s directory cache valid because single-instance (`inherited:ticket-09@2026-11-21`) — documented exceptions; stores swappable if horizontal scaling arrives. `check-link` is the highest-volume Care route but is a single indexed read dampened by consumer-side 15 s positive caching (PRD §6.1/NFR-CAR-03).

### 12.5 Health, jobs hooks & deploy checks

- `GET /health` — public liveness (UptimeRobot target via gateway).
- `GET /ready` — internal readiness; checks `care_db` ping + `broker_db` ping.
- Deploy: `medo-infra` `deploy.sh` health-gates `/health`+`/ready` ~60 s, auto-rollback to `.last-good` (`inherited:.scratch/medo-hld/issues/02-cicd-deploy-mechanism.md@2026-11-23` — identical binding across all HLDs).
- Jobs hook: `invite-expiry-sweep` runs embedded `node-cron` inside the service process — no worker service (`inherited:scheduled-jobs.md@2026-11-21`).

### 12.6 Assumptions register

| Assumption | Owner | Revisit trigger |
|---|---|---|
| Region ap-south-1 confirmed at AWS deploy | user | EC2 provisioning |
| Elastic IP reserved for stable `api.simmaps.com` A-record | user | DNS cutover (`inherited:ticket-01` carried note) |
| Cloudflare free-tier front layer deferred to V2 | user | V2 planning |
| Vercel preview deploys have no login in v1 | user | first preview needing auth |
| `inviteLink` frontend landing path exists on `app.simmaps.com` | frontend HLD | Frontend HLD authoring (OQ-HLD-CARE-01) |
| Single instance per service holds for Care's deploy lifetime | user/ops | first horizontal-scaling need (cache/limit store swap per ticket 09) |

## 13. Scalability, performance and capacity

Cited envelope (`platform-quality-baseline.md#load-envelope@2026-11-21`): <50 concurrent users, <5k dose events/day, <10k catalog entries, single `t3.micro` sizing. Latency classes (`#latency-targets`): public reads <300 ms p95 (`GET /v1/care/invites/{token}`, `GET /v1/care/links`, `GET /v1/care/invites`), public writes <500 ms p95 (invite/link mutations), internal <200 ms p95 (`check-link`, `patients/{id}/links`).

Care's position in the envelope:

- `check-link` is the platform's hottest internal route — every patient-scoped call across all services passes through it — dampened by mandatory consumer-side ~15 s positive caching (`inherited:ticket-09`); Care performs a single indexed live read per call (PRD §6.1). At <50 users this sits far below the envelope.
- Invite/link-management traffic is minimal (onboarding funnel only).
- Directory lookups are absorbed by the 60 s caller-side cache; accept/decline pay at most one Identity call per request.
- Stress point: none beyond envelope; `invite-expiry-sweep` scans pending invites hourly — table stays small (in-flight invites only).

Scaling model: scale-up-then-horizontally-per-service — single instance now; design must not preclude horizontal scaling. Statelessness holds: all durable state in `care_db`; the only non-scalable components are the in-memory rate-limit window and directory cache (documented exceptions, swappable stores — `inherited:ticket-09`). `check-link` has no cache by design — horizontal scaling is safe because every instance reads the same `care_db`.

## 14. Failure, recovery and degraded operation

| Dependency/Contract/Event | Failure mode | Required behavior | Mechanism class | HD-ref |
|---|---|---|---|---|
| `care_db` | timeout/unavailable | 503 JSON; all Care routes + check-link fail closed | fast-fail per baseline | — |
| `GET /v1/users/{id}` (Identity) | timeout/error on cache miss | fail-closed 503 retryable — displayName/email are required DTO + authz fields, no fail-open path (PRD §10.2/§8.1) | fail-closed deny per baseline | HD-CARE-06 |
| `GET /v1/users/{id}` | stale cache entry after `ProfileChanged`/`AccountDeleted` | bounded by 60 s TTL + event invalidation; email-match may briefly use stale email — accepted window (documented ticket 09) | TTL + event invalidation | — |
| Outbox → `broker_db.events` | broker_db unavailable | domain write still commits; outbox row persists; publisher retries | retryable via outbox republish; 5 attempts → `dead_letters` | — |
| `AccountDeleted` consumption | consumer down/crash mid-processing | offset advances only after success → redelivery; terminal-state guards make re-run idempotent | at-least-once + offset-after-success | HD-CARE-04 |
| `AccountDeleted` | duplicate/redelivered event | already-ended links/invites produce no new events; `eventId` dedupe | idempotent consumer per ticket 07 | — |
| `POST /v1/care/invites/{token}/accept` | patient deleted between invite and accept | reject — orphaned invite cannot create link (FR-CAR-012) | fail-closed business check | HD-CARE-05 |
| `POST /v1/care/links/{id}/end` | repeat end / unknown link | reject with no duplicate event | natural terminal-state guard | — |
| `GET /v1/care/check-link` | malformed/forged service JWT or user JWT | 401/403; live read only | stateless verify per ticket 06 | — |
| `invite-expiry-sweep` job | tick failure | log + Sentry + next tick retries; request-time expiry check still enforces (FR-CAR-004) | stateless tick per `scheduled-jobs.md` | — |
| Any route | malformed input/DTO violation | 4xx JSON; never crash | Zod validation at WebAPI | — |

### 14.1 Degraded modes & user-visible behavior

- `care_db` down: all Care routes + `check-link` return clean 503 — downstream services fail-closed deny on authz (their §14), so patient-scoped features pause rather than leak; frontend shows standard error states (frontend-map degraded states; frontend HLD owns UX detail).
- Identity directory down: Care serves cached directory entries within 60 s TTL; on cache miss fail-closed 503 — invite preview/links/accept/decline degrade, but `check-link`, link end, and invite create/cancel/resend still work (they need no directory data) — partial degrade is real and safe.
- `broker_db` down: domain writes still commit (outbox rows persist); events deliver late — `CareLinkEnded` invalidation lag means consumer positive caches may answer stale-active up to their TTL + outbox delay; documented bound, accepted at this scale.
- No cheap degrade for authz reads: `check-link` never serves stale or defaulted answers from Care's side — correctness over availability (FR-CAR-023).

### 14.2 Recovery semantics

- Restart/deploy: fully safe — all durable state in `care_db`; sessions are Identity-owned and unaffected; in-memory rate-limit windows + directory cache reset (self-heal within TTL — accepted, ticket 09).
- Event redelivery: outbox rows survive restarts; publisher resumes; `AccountDeleted` consumer advances `last_event_id` only after success → at-least-once (`inherited:ticket-07`).
- Dead letters: manual replay per `@medo/eventing`; watchdog + 30-day purge owned by Notification `broker-watchdog` — Care owns none of that machinery.
- `invite-expiry-sweep` after downtime: next tick scans all pending invites past `expiresAt` — catches up fully (stateless tick, no missed expiries; request-time check already enforced correctness).

### 14.3 Idempotency bindings per retryable command group

| Command group | Idempotency mechanism class |
|---|---|
| `POST /v1/care/links/invites` | natural — duplicate pending/active conflict guard (FR-CAR-002) |
| `POST /v1/care/invites/{token}/accept` | natural — token single-use consume is atomic; replay rejected |
| `POST /v1/care/invites/{token}/decline` | natural — token single-use consume is atomic; replay rejected |
| `POST /v1/care/invites/{id}/resend` | natural — resend timestamps + cap window; repeat within cap republishes same `inviteLink` (no new invite state) |
| `POST /v1/care/invites/{id}/cancel` | natural — terminal state absorbing; repeat rejected |
| `POST /v1/care/links/{id}/end` | natural — terminal state absorbing; repeat rejected, no dup event |
| `AccountDeleted` consumer | natural — terminal-state guards make reprocessing emit nothing new |
| `invite-expiry-sweep` | natural — status-transition guard emits `CareLinkInviteExpired` exactly once |

## 15. Operations: scheduled jobs, health and maintenance

| Job | Cadence | Purpose | Failure behavior |
|---|---|---|---|
| `invite-expiry-sweep` | Hourly at `:07` | Mark pending invites with `expiresAt <= now` expired + emit `CareLinkInviteExpired` once per invite | stateless tick: log + Sentry + next tick retries (`scheduled-jobs.md#care-service@2026-11-21`) |

No other jobs — request-time expiry enforcement (FR-CAR-004) is not a job; resend-cap windows and token TTLs are request-time checks. Zero invented jobs.

### 15.1 Health surface & readiness deps

`GET /health` public liveness; `GET /ready` internal readiness checking `care_db` ping + `broker_db` ping (§12.5, §10.2). Metrics deltas listed in §10.2.

### 15.2 Retention & maintenance duties owned

- `invite-expiry-sweep`: expiry transition + once-only `CareLinkInviteExpired` emission (the sweep's only write class).
- Terminal-state retention: ended links + terminal invites retained until `AccountDeleted` — no timed purge exists in v1 (PRD §9.4).
- `AccountDeleted` purge: links + invites involving the deleted user removed post-event-publication (HD-CARE-04 tx).
- Outbox row deletion after publish: inline publisher hygiene via `@medo/eventing` — not a cron job (`scheduled-jobs.md#platform-level`).
- Dead-letter purge (>30 d): NOT owned — Notification `broker-watchdog` is sole writer.
- Backups: none in v1 — accepted risk, stated.

## 16. Design decisions register

### HD-CARE-01: Internal block decomposition

- Status: accepted
- Context: §5 requires logical building blocks at responsibility granularity before LLD can place code (hld-standard §3.5; Architecture Standard layer model).
- Options: (a) single "care module" block — rejected: mixes invite rules, link rules, authz reads, orchestration; LLD would re-derive boundaries; (b) per-route blocks — rejected: fragments shared aggregates, LLD-leakage adjacent; (c) responsibility blocks aligned to Core aggregates + WebAPI/Infrastructure shells — chosen.
- Decision: ten blocks per §5 table — WebAPI surfaces (`webapi-public`, `webapi-internal`, `rate-limit`), Core aggregates (`invite-core`, `link-core`), Application orchestrators (`account-deletion-consumer`, `invite-expiry-sweep`), Infrastructure (`directory-client`, `persistence`, `eventing`).
- Rationale: mirrors Architecture Standard four-layer responsibilities; every contract/event traces to exactly one primary block; `check-link`/`patients/{id}/links` live in `link-core` because they are live-state reads over the CareLink aggregate, not a separate authz service.
- Consequences: LLD maps blocks to modules/folders; adding a block later = HLD revision.
- Inherited: no
- Links: §4.3, §5, Architecture Standard lines 356–366

### HD-CARE-02: Invite token storage class

- Status: accepted
- Context: FR-CAR-005 mandates hashed-at-rest, single-use, 7-day tokens delivered only via `inviteLink`; token format/mechanism is not fixed upstream.
- Options: (a) self-contained signed token (JWT-style) — rejected: cannot enforce single-use or instant invalidation without a store anyway; (b) opaque random token stored SHA-256 hashed in `care_db` — chosen: consistent with Identity's refresh/verify/reset token handling (HLD-MEDO-IDENTITY-001 HD-ID-03), atomic consume = row update, uniform dead-token response trivial to implement.
- Decision: opaque tokens, SHA-256 hashed at rest, single row per invite, consumed by atomic state transition; raw token appears only in `inviteLink` (event payload → email).
- Rationale: uniform credential-storage pattern across the platform; no token-signing key management; TTL + terminal states enforced at consume + sweep.
- Consequences: LLD defines token generation/encoding and row shape; `inviteLink` construction (base URL + path) is env/frontend-route bound — OQ-HLD-CARE-01.
- Inherited: no
- Links: FR-CAR-005/014, §10.6, §11.2, HD-ID-03 (Identity sibling pattern)

### HD-CARE-03: Resend-cap bookkeeping

- Status: accepted
- Context: FR-CAR-015 enforces 3 resends per rolling 24 h per invite; initial send is not counted (PRD §8 edge case). The window mechanics are not fixed upstream.
- Options: (a) fixed-window counter (resets at midnight/creation+24h) — rejected: violates "rolling 24 h" semantics; (b) stored resend timestamps per invite — chosen: append timestamp per resend, count entries within trailing 24 h; volume is tiny (≤3 meaningful entries per invite).
- Decision: resend timestamps persisted on the invite row; cap check = count of timestamps within trailing 24 h window at request time.
- Rationale: exact rolling-window semantics, no extra table, deterministic; LLD owns the storage shape.
- Consequences: LLD adds resend-timestamp storage to the invite aggregate; cap rejection is a 4xx conflict-class response.
- Inherited: no
- Links: FR-CAR-015, AC-CAR-015b, §14.3

### HD-CARE-04: `AccountDeleted` reaction shape

- Status: accepted
- Context: FR-CAR-026/027 require ending all links involving the user + cancelling their pending invites + one `CareLinkEnded` per link; atomicity granularity and `endedBy` value for deletion-driven ends were open (PRD OQ-CAR-03).
- Options: (a) per-link transactions — rejected: partial failure leaves mixed state requiring compensating logic; (b) one transaction for the whole reaction — chosen: find affected links + invites, then a single local tx ending all links (each with outbox `CareLinkEnded` row) + cancelling invites; idempotent via terminal-state guards.
- Decision: single-transaction reaction; `endedBy` = the deleted user's `userId` (the cause of the end — resolves OQ-CAR-03); purged rows removed in the same tx after outbox insert.
- Rationale: deletion fan-in is rare and bounded (a user's link count is small); atomicity removes partial-state risk; attributing `endedBy` to the deleted account is truthful and matches the payload contract `{linkId, patientId, caregiverId, endedBy}`.
- Consequences: LLD implements the batch reaction; surviving party sees "link ended" with the deleted account as `endedBy` — frontend renders per its own rules.
- Inherited: partial — reaction requirement `inherited:PRD@1.0#FR-CAR-026/027`; tx shape + `endedBy` value are new.
- Links: FR-CAR-026/027, OQ-CAR-03 → resolved-by HD-CARE-04, §8.4 FIG-CARE-04-4, §14

### HD-CARE-05: Accept/decline authz-check ordering

- Status: accepted
- Context: accept/decline require session + role + account-email match resolved via Identity directory (FR-CAR-010/011) before any state change; ordering vs the local transaction is not fixed upstream.
- Options: (a) directory call inside the DB transaction — rejected: holds locks across a network call, couples tx lifetime to Identity availability; (b) directory checks before tx, then atomic local transition — chosen: token resolve → invite state check → directory email/role match + patient-exists check → single local tx (invite terminal + link create + outbox).
- Decision: all peer reads happen pre-transaction; the local tx performs only `care_db` writes + outbox insert.
- Rationale: fail-closed authz needs no transactional coupling; mirrors Identity HLD HD-ID-06 deletion-check pattern; residual race (email changed between check and tx) bounded by 60 s directory TTL — accepted.
- Consequences: LLD implements workflow ordering in `invite-core`; a directory outage blocks accept/decline but not other routes (§14.1).
- Inherited: partial — email-match requirement `inherited:PRD@1.0#FR-CAR-011`; tx boundary is new.
- Links: FR-CAR-009…012, §8.4 FIG-CARE-04-2, §14

### HD-CARE-06: Directory-lookup failure policy

- Status: accepted
- Context: Care needs Identity directory data for preview displayName, links-list displayName, and accept/decline email match; PRD §10.2 mandates fail-closed 503 on cache miss + Identity down, but routes differ in whether directory data is strictly required.
- Options: (a) uniform fail-closed on every route — rejected: would needlessly down `check-link`/link-end/invite-create which need no directory data; (b) per-route requirement classification — chosen: directory-required routes (preview, links list, accept, decline) fail closed on cache miss; directory-free routes proceed normally.
- Decision: directory-dependent routes fail closed 503 on cache miss + Identity unavailable; directory-free routes unaffected; 60 s TTL + `ProfileChanged`/`AccountDeleted` invalidation bounds staleness.
- Rationale: matches PRD §10.2 exactly; minimizes blast radius — authz substrate (`check-link`) stays up during Identity outages; email-match correctness never degrades to fail-open.
- Consequences: LLD marks which Core rules require directory resolution; §14.1 documents the partial-degrade behavior.
- Inherited: partial — fail-closed rule `inherited:PRD@1.0#§10.2` + `ticket-09` cache binding; per-route classification is new.
- Links: FR-CAR-006/011/021, §6.2, §10.3, §14.1

## 17. Traceability matrix

| PRD element (goal/FR/NFR-group) | Design element (§/block/HD) | Contract(s)/Event(s) | Verification surface |
|---|---|---|---|
| G-1 invite create/resend/cap | §5 `invite-core`; HD-CARE-02/03; §7.1 | `POST /v1/care/links/invites`, `.../resend`; `CareLinkInviteCreated` | contract + integration tests (PRD §15) |
| G-2 accept/decline → link | §5 `invite-core`+`link-core`; HD-CARE-05; §8.4 FIG-CARE-04-2 | `.../accept`, `.../decline`; `CareLinkCreated`, `CareLinkInviteDeclined` | integration tests (Identity stubbed) |
| G-3 either-side end + instant revoke | §5 `link-core`; §8.4 FIG-CARE-04-3 | `POST /v1/care/links/{id}/end`, `GET /v1/care/links`; `CareLinkEnded` | integration tests |
| G-4 synchronous authz answer | §5 `link-core`/`webapi-internal`; §8.4 FIG-CARE-04-5 | `check-link`, `patients/{id}/links` | contract tests |
| G-5 deletion safety both directions | §5 `account-deletion-consumer`; HD-CARE-04/06; §8.4 FIG-CARE-04-4 | `AccountDeleted` consume; `CareLinkEnded`; `patients/{id}/links` (providing side for Identity) | integration tests |
| G-6 expiry enforcement + once-only event | §5 `invite-core`+`invite-expiry-sweep`; §15 | request-time expiry + sweep; `CareLinkInviteExpired` | integration test w/ mocked clock + job run |
| NFR-CAR-01/03 latency/scale | §13 | all §7.1 rows | `/metrics` RED + route-class checks |
| NFR-CAR-02 availability | §10.3, §14 | `care_db`, Identity directory, `broker_db` | `/ready` deps + failover check |
| NFR-CAR-04 security/authz | §10.1, §11, HD-CARE-02/05 | token rules, email match, service JWT | contract tests on claims/token/authz |
| NFR-CAR-05 data/privacy | §6.4, §10.6, HD-CARE-02/04 | retention + `AccountDeleted` purge | consumer-run metrics + audit |
| NFR-CAR-06 observability | §10.2, §15.1 | `/metrics`, `/health`, `/ready` | metric checks + smoke tests |
| Platform jobs baseline | §15 | `invite-expiry-sweep` | job success/fail counter |
| Every §5 block | — | traced via §7/§8 tables above | — |
| Every §7/§8 contract/event | — | all rows carried in §17 groups above | — |

## 18. Glossary, assumptions, risks and open questions

### 18.1 Glossary deltas

Terms used → `GLOSSARY.md` anchors: **Patient**, **Caregiver**, **Care Link**, **Care Link Invite**. PRD-flagged technical terms confirmed in use here: **check-link**, **Invite token**, **Fresh cycle**, **Invite attempt** — carried as `proposed-glossary-entry` for promotion (unchanged from PRD §14; HLD adds no new domain terms). Avoid-list compliance: no "friend/request/connection" for Care Link or invite; "account" used only for the Identity-owned aggregate; no "alarm/alert" for Reminder (Care emits no reminders).

### 18.2 Assumptions

| Assumption | Owner | Revisit trigger |
|---|---|---|
| Single instance per service holds for Care's deploy lifetime | user/ops | first horizontal-scaling need (cache/limit store swap per ticket 09) |
| `care_db` logical DB + dedicated DB user provisioned by compose/migration tooling | LLD | LLD persistence design |
| SSM Parameter Store reachable from EC2 instance role for secrets | user/ops | AWS deploy (`inherited:ticket-02`) |
| Identity reachable on Docker network for directory lookups | ops | compose topology change |
| `inviteLink` base = `https://app.simmaps.com` per domain ticket; exact invite-landing path is a frontend route | frontend HLD | Frontend HLD authoring (OQ-HLD-CARE-01) |
| Vercel preview origins remain non-allowlisted in v1 | user | preview-auth requirement (`inherited:ticket-01/05` carried note) |

### 18.3 Risks

| Risk | Mitigation / accepted-risk citation |
|---|---|
| Single-instance ceiling / single Postgres container blast radius | accepted at envelope scale — `platform-quality-baseline.md` sizing; scale-up path §13 |
| `check-link` is a single-point authz substrate — Care outage denies all patient-scoped calls | fail-closed by design; ~99% availability target; consumer 15 s positive cache absorbs blips (`inherited:ticket-09`) |
| ~10 s event latency delays `CareLinkEnded` consumer invalidation | bounded by consumer 15 s positive TTL — worst-case stale-active ≈25 s, documented instant-revoke bound (Map 3 t09/PRD §8) |
| Directory cache staleness: email-match could use ≤60 s-old email | bounded by TTL + `ProfileChanged` invalidation; accept window is seconds-scale (HD-CARE-06) |
| No backups v1 — link/invite data loss on host failure | accepted risk — `platform-quality-baseline.md` retention table |
| Orphaned invites addressed to a deleted caregiver's email | accepted limitation — cannot map email→userId pre-accept; expires naturally or fails at accept (PRD §8/§9.4) |
| Invite token in `inviteLink` is a bearer locator | hashed at rest + single-use + TTL + uniform dead-token response + public rate limit (HD-CARE-02, §11.4) |

### 18.4 Open questions

- OQ-HLD-CARE-01: `inviteLink` landing path on `app.simmaps.com` (e.g., `/invite/{token}` route shape) — owner: frontend HLD; blocks-LLD: **no** (Care emits the link; path is frontend-owned, env-configurable).
- OQ-CAR-01 (carried from PRD): `inviteLink` base URL — **resolved-by: `.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22`** (`app.simmaps.com`); residual path detail = OQ-HLD-CARE-01.
- OQ-CAR-03 (carried from PRD): `endedBy` marker on `AccountDeleted`-driven `CareLinkEnded` — **resolved-by: HD-CARE-04** (deleted `userId`).
- OQ-CAR-04 (carried from PRD): invite/link retention — **confirmed**: retained until either party's `AccountDeleted`, no timed purge in v1 (§6.4/§15.2).
- No `OQ-HLD-SYS` items — no cross-HLD inconsistency surfaced.

### 18.5 TBD register

None — `TBD-hld:` items: zero. All structural choices resolved via §16 `HD-` records or cited upstream.

## Appendix A. LLD-readiness checklist result

- Result: **pass**
- Date: 23-11-26 07-32-35 UTC
- Checker: Devin (self-check vs `hld-standard.md` §7 + `hld.schema.json` via `shared/scripts/validate_hld.py`)
- Conditions: none — all §7 items verified: header complete with approved upstream PRD; zero open `blocks-LLD` items; all `HD-` records `accepted`; 100% catalog contract/event coverage (§7.1 = 8 public + 2 internal rows verbatim; §8.1 = 5 published, §8.2 = 1 consumed `AccountDeleted`); every consumed contract has a §14 failure row; every multi-service workflow has FIG + coordination model; jobs diffed vs `scheduled-jobs.md` (1 owned, zero invented); §17 covers all PRD goal/FR/NFR groups; zero LLD-leakage identifiers; all FIGs referenced and consistent with tables.

## Appendix B. Revision history

None — initial version
