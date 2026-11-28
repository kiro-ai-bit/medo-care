---
lld_id: LLD-MEDO-CARE-001
application: Medo
component: Care
profile: backend-microservice
version: "1.0"
status: approved
author: Devin
approver: Sir Asim
approval_date: 24-11-26 14-50-52 UTC
upstream:
  hld: docs/hld/care/HLD-MEDO-CARE-001.md@1.0
  prd: docs/prd/care/PRD-MEDO-CARE-001.md@1.0
  service_catalog: docs/contracts/service-catalog.md@2026-11-22
  frontend_map: docs/contracts/frontend-map.md@2026-11-22
  feature_list: docs/features/feature-list.md@2026-11-20
  architecture_standard: docs/architecture/MicroservicesApps-Architecture-Standard.md
  quality_baseline: docs/architecture/platform-quality-baseline.md@2026-11-21
  observability: docs/architecture/platform-observability.md@2026-11-21
  scheduled_jobs: docs/architecture/scheduled-jobs.md@2026-11-21
  glossary: GLOSSARY.md@2026-11-21
  locked_decisions: .scratch/medo-backend/issues/01-10 @2026-11-21; .scratch/medo-hld/issues/01-03 @2026-11-22/23; .scratch/medo-lld/issues/01-05 @2026-11-23/24
downstream: [tasks]
task_readiness: pass
supersedes: none
superseded_by: null
---

# LLD-MEDO-CARE-001: Care Service — Care Links, invites, and link authorization

## 1. Document control header

Care | backend-microservice | HLD-MEDO-CARE-001@1.0 | approved

## 2. Design context and scope

### 2.1 Upstream HLD consumed

`HLD-MEDO-CARE-001@1.0` (status: approved, `lld_readiness: pass`). Sections/blocks consumed by reference: §2 goals DG-CARE-1…6; §4 boundary statement + invariants; §5 all ten blocks (`webapi-public`, `webapi-internal`, `invite-core`, `link-core`, `directory-client`, `account-deletion-consumer`, `invite-expiry-sweep`, `persistence`, `eventing`, `rate-limit`); §6 data architecture (`care_db` ownership, entity inventory, consistency model, retention); §7 external contracts (8 public + 2 internal REST rows + 1 consumed internal contract); §8 events (5 published, 1 consumed `AccountDeleted`) + workflows FIG-CARE-04-1…5; §9 frontend surface; §10 cross-cutting; §11 security; §12 deployment; §13 scaling; §14 failure/recovery/idempotency; §15 jobs; §16 HD-CARE-01…06; §17 traceability; §18 OQ register (OQ-HLD-CARE-01 carried here).

### 2.2 Component place in system

The Care Service is the `medo-care` repository — one autonomous repo under GitHub owner `kiro-ai-bit` (`inherited:.scratch/medo-lld/issues/02-repo-shared-package-layout.md@2026-11-23`), built as the `care` container in the shared Docker Compose stack on AWS EC2 `t3.micro` (`inherited:HLD-MEDO-CARE-001@1.0#12.1`). It realizes the HLD's ten blocks as modules inside `Infrastructure/`, `Core/`, `Application/`, `WebAPI/` + `planning/` + `tests/` (Architecture Standard lines 169–218). It does NOT design: user accounts/sessions/JWT issuance (Identity), invite email delivery/feed/push (Notification), medicine/schedule/dose data, gateway routing (Caddy), frontend screens (Frontend LLD), or `@kiro-ai-bit/eventing` package internals.

### 2.3 Implementation goals

- LG-CARE-1: Every catalog contract row (8 public + 2 internal) has a route module + handler signature + request/response DTO schema. [`service-catalog.md#care-service@2026-11-22`; HLD §7.1]
- LG-CARE-2: `care_db` schema fully specified — invites, links, consumer-offset state — with columns, constraints, indexes, migrations. [HLD §6.1; `inherited:ticket-03`]
- LG-CARE-3: Invite token lifecycle (generate → hash → single-use consume → expiry) and resend-cap algorithms are implementable without decisions. [HD-CARE-02/03; FR-CAR-004/005/014/015]
- LG-CARE-4: Every event-emitting write proves same-transaction outbox participation; `AccountDeleted` reaction is a single atomic tx per HD-CARE-04. [`inherited:ticket-07`; HD-CARE-04]
- LG-CARE-5: `invite-expiry-sweep` tick internals + publisher/consumer worker loops specified. [`scheduled-jobs.md#care-service@2026-11-21`]
- LG-CARE-6: Identity directory client + 60 s caller-side cache with concrete key/TTL/invalidation. [`inherited:ticket-09`]
- LG-CARE-7: `check-link` + `patients/{id}/links` internal surface has service-JWT verification spec + live-read semantics. [FR-CAR-023/025; `inherited:ticket-05/06`]

### 2.4 Implementation non-goals

- Invite email content/templates → Notification LLD.
- Invite-link landing page/route → Frontend LLD (OQ-HLD-CARE-01; link base is env config here).
- `@kiro-ai-bit/{eventing,rate-limit,contracts}` package internals → `medo-shared` repo.
- Consumer-side check-link caching (15 s positive-only) → each consuming service's own LLD (`inherited:ticket-09`).
- Task sequencing/estimates → downstream `tasks` stage.

### 2.5 Inherited decisions

- Runtime/framework Node.js + TypeScript + Fastify + Drizzle (`inherited:.scratch/medo-backend/issues/01-backend-runtime-framework.md@2026-11-20`).
- Deployment: `care` container, Docker Compose on EC2, `.env` local / SSM prod (`inherited:…/02-deployment-model-hosting.md@2026-11-20`; `.scratch/medo-hld/issues/02-cicd-deploy-mechanism.md@2026-11-23`).
- DB: self-hosted Postgres, `care_db` + own DB user, `drizzle-kit` migrations (`inherited:…/03-database-technology.md@2026-11-21`).
- API gateway: Caddy public-route table; internal routes unreachable publicly + service-JWT gated (`inherited:…/05-api-gateway-entry-point.md@2026-11-21`).
- Auth: user JWTs verified via Identity JWKS; internal service JWTs `iss=medo-<caller>`, `aud=medo-care`, 5-min (`inherited:…/06-auth-token-mechanics.md@2026-11-21`).
- Events: per-service outbox same-tx → `broker_db.events`; sequential in-order consumers, `last_event_id` offsets, `eventId` dedupe, 5 attempts → `dead_letters`; package = `@kiro-ai-bit/eventing` (`inherited:…/07-message-broker-event-transport.md@2026-11-21`; rename per `.scratch/medo-lld/issues/02@2026-11-23`).
- Rate limits: public 30/min/IP, auth'd writes 60/min/userId, auth'd reads 300/min/userId, internal exempt, 429 + `Retry-After` (`inherited:…/09-rate-limiting-caching.md@2026-11-21`).
- Directory caller-side cache obligation: 60 s TTL + event invalidation (`inherited:…/09-rate-limiting-caching.md@2026-11-21`; binding detail §11/LD-CARE-06).
- HLD `HD-CARE-01…06` — all `accepted`; realized here (HD-CARE-02 → LD-CARE-02, HD-CARE-03 → LD-CARE-03, HD-CARE-04 → §8.10/§9, HD-CARE-05 → §8.4, HD-CARE-06 → §14.1).
- Error envelope `{error:{code,message,requestId}}` — sibling convention `LD-ID-12` (`inherited:docs/lld/identity/LLD-MEDO-IDENTITY-001.md@0.1-draft#LD-ID-12`; flagged `OQ-LLD-SYS-01`).
- Baselines: `platform-quality-baseline.md@2026-11-21`, `platform-observability.md@2026-11-21`, `scheduled-jobs.md@2026-11-21`.

## 3. Repository structure and module map

### 3.1 Repository declaration (backend profile §4.1)

Repository: `medo-care` (public, MIT) under GitHub owner `kiro-ai-bit`; consumes `@kiro-ai-bit/{eventing,rate-limit,contracts,eslint-config,tsconfig,test-utils}` from GitHub Packages, exact-pinned + committed lockfile (`inherited:.scratch/medo-lld/issues/02@2026-11-23`). Logical namespaces: `Medo.Care.Infrastructure`, `Medo.Care.Core`, `Medo.Care.Application`, `Medo.Care.WebAPI`. Import convention (LD-CARE-01): path aliases `@core/*`, `@application/*`, `@infrastructure/*`, `@webapi/*` via `@kiro-ai-bit/tsconfig`; layer direction enforced by ESLint boundaries. `planning/` holds pointers to approved PRD/HLD/LLD. Bootstrap unit: `src/bootstrap.ts` → `buildApp()`.

```
medo-care/
├── Infrastructure/
│   ├── Persistence/        # schema/, repositories, outbox writes
│   ├── Eventing/           # ensure-DDL, publisher/consumer worker config
│   └── IdentityClient/     # directory client + cache + service-JWT mint
├── Core/
│   ├── Invite/             # invite lifecycle rules
│   ├── Link/               # link rules + check-link + inventory
│   └── Tokens/             # invite token derive/hash/consume helpers
├── Application/
│   ├── AccountDeletion/    # AccountDeleted reaction orchestration
│   └── InviteExpirySweep/  # hourly expiry tick
├── WebAPI/
│   ├── Public/             # 8 public Care routes + platform surface
│   ├── Internal/           # check-link + patients/{id}/links
│   ├── Authn/              # user-JWT + service-JWT guards, error handler
│   └── RateLimit/          # rate-limit binding
├── planning/               # pointers to approved docs
├── tests/{unit,integration,contract,e2e}/
└── src/bootstrap.ts
```

### 3.2 Module map

| Module ID | Responsibility | Physical path | Layer | HLD block | LD-ref |
|---|---|---|---|---|---|
| `webapi-public-routes` | 8 public Care routes + `/health` `/ready` `/metrics` platform surface | `WebAPI/Public/` | WebAPI | `webapi-public` | — |
| `webapi-internal-routes` | `check-link` + `patients/{id}/links` service-JWT routes | `WebAPI/Internal/` | WebAPI | `webapi-internal` | — |
| `webapi-authn` | user-JWT verify (JWKS), service-JWT verify, error handler | `WebAPI/Authn/` | WebAPI | `webapi-public` (shared guard) | LD-CARE-07 |
| `webapi-rate-limit` | rate-limit plugin registration + class bindings | `WebAPI/RateLimit/` | WebAPI | `rate-limit` | — |
| `core-invite` | invite create/preview/accept/decline/resend/cancel/list rules + expiry transition | `Core/Invite/` | Core | `invite-core` | LD-CARE-02/03/04/09 |
| `core-link` | link create-on-accept, list, end, check-link, patient inventory | `Core/Link/` | Core | `link-core` | LD-CARE-04/09/11 |
| `core-tokens` | invite token derive/hash helpers | `Core/Tokens/` | Core | `invite-core` | LD-CARE-02 |
| `app-account-deletion-consumer` | `AccountDeleted` reaction orchestration | `Application/AccountDeletion/` | Application | `account-deletion-consumer` | LD-CARE-08 |
| `app-invite-expiry-sweep` | hourly expiry tick | `Application/InviteExpirySweep/` | Application | `invite-expiry-sweep` | — |
| `infra-persistence` | Drizzle schema, repositories, outbox writes, consumer offsets | `Infrastructure/Persistence/` | Infrastructure | `persistence` | LD-CARE-03/09 |
| `infra-eventing` | `@kiro-ai-bit/eventing` ensure-DDL + publisher + `AccountDeleted` consumer | `Infrastructure/Eventing/` | Infrastructure | `eventing` | — |
| `infra-identity-client` | `GET /v1/users/{id}` client + 60 s cache + invalidation + service-JWT mint + JWKS verify support | `Infrastructure/IdentityClient/` | Infrastructure | `directory-client` | LD-CARE-06 |

HLD block → module coverage: `webapi-public`→webapi-public-routes/webapi-authn/webapi-rate-limit; `webapi-internal`→webapi-internal-routes/webapi-authn; `invite-core`→core-invite/core-tokens; `link-core`→core-link; `directory-client`→infra-identity-client; `account-deletion-consumer`→app-account-deletion-consumer; `invite-expiry-sweep`→app-invite-expiry-sweep; `persistence`→infra-persistence; `eventing`→infra-eventing; `rate-limit`→webapi-rate-limit. Zero orphans both directions.

### 3.3 Bootstrap registration order (backend profile §4.1)

`buildApp()` registers: (1) Pino logger + `X-Request-Id` hook; (2) error-handler plugin; (3) rate-limit plugin (`@kiro-ai-bit/rate-limit`); (4) authN guards (user-JWT via Identity JWKS, service-JWT via static pubkey config); (5) Zod route registration per module; (6) `infra-eventing` ensure-DDL + publisher worker + `AccountDeleted` consumer worker; (7) `app-invite-expiry-sweep` node-cron `7 * * * *`; (8) platform routes. Env validation (`loadConfig`) runs first — fail-fast (§13).

## 4. Module and unit detailed design

Signatures use §6.6 notation; DTO/schema type names referenced from §5/§6. Private helpers implied by public signatures are not listed.

### 4.1 `webapi-public-routes`: public Care routes + platform surface

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `registerInviteRoutes` | function | `(app: FastifyInstance, deps: InviteRouteDeps): Promise<void>` | Registers `POST /v1/care/links/invites`, `GET /v1/care/invites/{token}`, `POST .../accept`, `.../decline`, `POST /v1/care/invites/{id}/resend`, `.../cancel`, `GET /v1/care/invites` | `core-invite`, `webapi-authn` | §6 invite rows |
| `registerLinkRoutes` | function | `(app: FastifyInstance, deps: LinkRouteDeps): Promise<void>` | Registers `GET /v1/care/links`, `POST /v1/care/links/{id}/end` | `core-link`, `webapi-authn` | §6 link rows |
| `registerPlatformRoutes` | function | `(app: FastifyInstance, deps: PlatformDeps): Promise<void>` | `/health` liveness, `/ready` (care_db+broker_db pings), `/metrics` | `infra-persistence`, `infra-eventing` | §6 platform surface |

### 4.2 `webapi-internal-routes`: internal authz surface

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `registerInternalRoutes` | function | `(app: FastifyInstance, deps: InternalRouteDeps): Promise<void>` | Registers `GET /v1/care/check-link`, `GET /v1/care/patients/{id}/links` behind `serviceAuthGuard` | `core-link` | §6 internal rows |

### 4.3 `webapi-authn`: guards + error handler

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `userAuthGuard` | function | `(request: FastifyRequest) => Promise<UserClaims>` | Verify Bearer user JWT via Identity JWKS (`iss=medo-identity`, `aud` app, `exp`); 401 on failure | `infra-identity-client/verifyUserJwt` | §6 session routes |
| `serviceAuthGuard` | function | `(request: FastifyRequest) => Promise<ServiceClaims>` | Verify service JWT: `iss` known peer, `aud='medo-care'`, `exp`, static pubkey config | `infra-identity-client/verifyServiceJwt` | §6 internal rows |
| `verifyUserJwt` | function | `(token: string, jwks: JSONWebKeySet): Promise<UserClaims>` | Local jose verify; `kid` rotation tolerance via JWKS refetch on unknown kid | `jose` | ticket-06 |
| `errorHandler` | function | `(err: unknown, request: FastifyRequest, reply: FastifyReply) => void` | Single mapping point thrown error → status+code (§14) | — | §14 |

### 4.4 `webapi-rate-limit`: rate-limit binding

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `registerRateLimit` | function | `(app: FastifyInstance): Promise<void>` | Registers `@kiro-ai-bit/rate-limit` plugin + per-route class table §12 | plugin | HLD `rate-limit` block |

### 4.5 `core-invite`: invite lifecycle rules

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `createInvite` | function | `(cmd: CreateInviteCommand, actor: UserClaims): Promise<InviteCreatedDto>` | Patient-session create: normalize email, dup guards, token derive, tx insert + outbox `CareLinkInviteCreated` | repos, `core-tokens`, directory-free | FR-CAR-001/002/003 |
| `previewInvite` | function | `(rawToken: string): Promise<InvitePreviewDto>` | Token → pending+unexpired invite → directory displayName → DTO; dead → uniform not-found | repos, `infra-identity-client` | FR-CAR-006/007/008 |
| `acceptInvite` | function | `(rawToken: string, actor: UserClaims): Promise<AcceptedInviteDto>` | Session+email-match authz pre-tx → tx: invite accepted + link + outbox `CareLinkCreated` | repos, directory, `core-link` | FR-CAR-009…012/014 |
| `declineInvite` | function | `(rawToken: string, actor: UserClaims): Promise<DeclinedInviteDto>` | Same authz → tx: invite declined + outbox `CareLinkInviteDeclined` | repos, directory | FR-CAR-013/014 |
| `resendInvite` | function | `(inviteId: string, actor: UserClaims): Promise<InviteResentDto>` | Patient-owned pending+unexpired → rolling-24h cap check → append timestamp + outbox `CareLinkInviteCreated` (same payload) | repos | FR-CAR-015/017 |
| `cancelInvite` | function | `(inviteId: string, actor: UserClaims): Promise<InviteCancelledDto>` | Patient-owned pending → tx status cancelled, token dead, no event | repos | FR-CAR-016/017 |
| `listInvites` | function | `(actor: UserClaims): Promise<InviteListDto>` | Caller-scoped pending invites both directions; caregiver side resolves patient displayName via directory | repos, `infra-identity-client` | FR-CAR-028 |
| `expireInviteIfDue` | function | `(inviteId: string, tx: DbTx): Promise<boolean>` | Request-time expiry: pending && expiresAt<=now → status expired + outbox `CareLinkInviteExpired` once | repos | FR-CAR-004/018 |
| `transitionInvite` | repository | `(tx: DbTx, inviteId: string, from: InviteStatus, to: InviteStatus, patch?: object): Promise<CareLinkInvite>` | Guarded status UPDATE `WHERE status=from` — atomic single-use/terminal guard | `infra-persistence` | §8 invariants |

Rationale: one Core module per HLD aggregate (`invite-core`); token mechanics factored to `core-tokens` because derivation+hashing is shared by preview/accept/decline/resend and is pure (no I/O) — keeps `core-invite` focused on workflow.

### 4.6 `core-link`: link rules + authz reads

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `createLinkForAccept` | function | `(tx: DbTx, patientId: string, caregiverId: string, caregiverEmail: string): Promise<CareLink>` | Insert active link inside accept tx; partial-unique violation → conflict | `infra-persistence` | FR-CAR-009 |
| `listLinks` | function | `(actor: UserClaims): Promise<LinkListDto>` | Active links where caller is patient or caregiver + counterpart displayName via directory | repos, `infra-identity-client` | FR-CAR-021 |
| `endLink` | function | `(linkId: string, actor: UserClaims): Promise<EndedLinkDto>` | Either-party authz → tx: ended+endedBy+outbox `CareLinkEnded`; repeat/unknown → reject | repos | FR-CAR-022 |
| `checkLink` | function | `(patientId: string, caregiverId: string): Promise<CheckLinkDto>` | Live indexed read active link → `{active}`; no cache ever | repos | FR-CAR-023 |
| `listPatientLinks` | function | `(patientId: string): Promise<PatientLinksDto>` | Active `{linkId, caregiverId}` pairs | repos | FR-CAR-024 |
| `findActiveLinkByPair` | function | `(tx: DbTx, patientId: string, caregiverId: string): Promise<CareLink \| null>` | Active-link existence read (dup guard + check-link share) | `infra-persistence` | FR-CAR-002/023 |
| `findActiveLinkByEmail` | function | `(tx: DbTx, patientId: string, caregiverEmail: string): Promise<CareLink \| null>` | FR-CAR-002b duplicate-active check via `caregiver_email` snapshot (LD-CARE-09) | `infra-persistence` | FR-CAR-002b |

### 4.7 `core-tokens`: invite token mechanics

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `deriveInviteToken` | function | `(inviteId: string, secret: string): string` | `base64url(HMAC-SHA256(inviteId, INVITE_TOKEN_SECRET))` — deterministic, recomputable for resend (LD-CARE-02) | `node:crypto` | HD-CARE-02, FR-CAR-015 |
| `hashInviteToken` | function | `(rawToken: string): string` | SHA-256 hex of raw token — stored/lookup form | `node:crypto` | FR-CAR-005 |
| `buildInviteLink` | function | `(rawToken: string, base: string): string` | `${INVITE_LINK_BASE}${rawToken}` | — | `CareLinkInviteCreated.inviteLink` |

### 4.8 `app-account-deletion-consumer`: `AccountDeleted` reaction

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `handleAccountDeleted` | function | `(event: AccountDeletedEvent): Promise<void>` | Single tx per HD-CARE-04/LD-CARE-08: end links involving user + outbox `CareLinkEnded` per link + cancel+purge patient's pending invites + purge all rows involving user | repos, `infra-persistence` | FR-CAR-026/027 |

### 4.9 `app-invite-expiry-sweep`: expiry tick

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `inviteExpirySweepTick` | function | `(): Promise<{expired: number}>` | Scan pending invites `expiresAt<=now` → per-invite tx via `expireInviteIfDue` | `core-invite`, repos | FR-CAR-019 |
| `registerInviteExpirySweep` | function | `(scheduler: node-cron): void` | `node-cron` registration `7 * * * *` | — | §10 |

### 4.10 `infra-persistence`: schema + repositories

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `db` | module | drizzle client on `DATABASE_URL` | `care_db` connection | `drizzle-orm` | §5 |
| `invitesRepo` | repository | `findByTokenHash`, `findById`, `insert`, `listPendingForPatient`, `listPendingForEmail`, `transitionInvite`, `appendResendTimestamp`, `findPendingExpired`, `deleteByPatientId` | Invite aggregate persistence | `db` | §5.1 |
| `linksRepo` | repository | `insert`, `findById`, `findActiveByPair`, `findActiveByEmail`, `listActiveForUser`, `endLink`, `listActiveForPatient`, `deleteInvolvingUser` | Link aggregate persistence | `db` | §5.2 |
| `consumerOffsetsRepo` | repository | `getOffset`, `advanceOffset` | `last_event_id` per consumer | `db` | §5.4 |
| `outboxWriter` | repository | `appendOutbox(tx, event)` | Outbox row inside caller tx (all 5 events) | `@kiro-ai-bit/eventing` types | §7 |

### 4.11 `infra-eventing`: publisher + consumer binding

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `ensureEventingSchema` | function | `(): Promise<void>` | ensure-DDL for outbox + broker tables at boot | `@kiro-ai-bit/eventing` | §5.3/§7 |
| `startPublisherWorker` | function | `(): Promise<void>` | 5 s poll drain `care_db.outbox` → `broker_db.events` | package | §10 |
| `startAccountDeletedConsumer` | function | `(): Promise<void>` | sequential poll `broker_db.events` → dispatch `AccountDeleted` → `handleAccountDeleted`; offset after success | package, `app-account-deletion-consumer` | §7/§10 |

### 4.12 `infra-identity-client`: directory + auth clients

| Unit | Kind | Signature | Responsibility | Depends on | Realizes |
|---|---|---|---|---|---|
| `getDirectoryEntry` | function | `(userId: string): Promise<DirectoryEntryDto \| null>` | `GET /v1/users/{id}` service-JWT call + 60 s cache read-through | `identityDirectoryClient`, cache | §11, FR-CAR-006/011/021 |
| `identityDirectoryClient` | function | `(userId: string): Promise<DirectoryEntryDto \| null>` | HTTP call `IDENTITY_SERVICE_URL` + `mintServiceToken(iss=medo-care,aud=medo-identity)`; 3 s+1 retry/200 ms baseline | `jose`, `fetch` | §11 |
| `directoryCache` | module | `{get(userId), set(userId,dto), invalidate(userId), invalidateAll()}` | In-process Map, TTL `DIRECTORY_CACHE_TTL_MS=60000`, invalidation on `AccountDeleted` (LD-CARE-06) | — | ticket-09 |
| `mintServiceToken` | function | `(aud: string): Promise<string>` | Sign 5-min service JWT with `SERVICE_PRIVATE_KEY` | `jose` | ticket-06 |
| `verifyServiceJwt` | function | `(token: string): Promise<ServiceClaims>` | Verify caller service JWT vs `SERVICE_PUBLIC_KEYS` static config | `jose` | §11 inbound |
| `fetchJwks`/`jwksCache` | module | `{get(): Promise<JSONWebKeySet>}` | Fetch `IDENTITY_JWKS_URL` JWKS, cache 300 s, refetch on unknown `kid` | `fetch` | user-JWT verify |

FIG-CARE-01: module/component diagram

```mermaid
flowchart TB
    subgraph WebAPI
        PUB[webapi-public-routes<br/>8 public routes + platform]
        INT[webapi-internal-routes<br/>check-link + patients/links]
        AUTH[webapi-authn<br/>guards + errorHandler]
        RL[webapi-rate-limit]
    end
    subgraph Core
        INV[core-invite]
        LNK[core-link]
        TOK[core-tokens]
    end
    subgraph Application
        DEL[app-account-deletion-consumer]
        SWP[app-invite-expiry-sweep]
    end
    subgraph Infrastructure
        PER[infra-persistence<br/>care_db repos + outbox]
        EVT[infra-eventing<br/>publisher + consumer]
        IDC[infra-identity-client<br/>directory + JWT]
    end
    PUB --> INV & LNK & AUTH
    INT --> LNK & AUTH
    INV --> TOK & PER & IDC
    LNK --> PER & IDC
    DEL --> PER
    SWP --> INV
    EVT --> DEL
    PER --> PER
```

## 5. Data model and persistence design

Owned store: `care_db` only (`inherited:ticket-03`). `broker_db` tables owned by `@kiro-ai-bit/eventing` — cited, never redefined. Drizzle schema files under `Infrastructure/Persistence/schema/`: `invites.ts`, `links.ts`, `consumer_offsets.ts`, `outbox.ts`; `snake_case` plural tables; `uuid` PKs (`gen_random_uuid()`), `text`+CHECK enums, `timestamptz` times, `timestamptz[]` arrays. Migrations `NNNN-<slug>` via `drizzle-kit` at deploy.

### 5.1 `care_link_invites`

Purpose: Care Link Invite aggregate (HLD §6.1). Owning unit: `infra-persistence/invitesRepo` + `core-invite`.

| Column | Type | Nullable | Default | Constraints | Notes |
|---|---|---|---|---|---|
| `id` | `uuid` | no | `gen_random_uuid()` | PK | Invite ID used in `/invites/{id}` routes + event payloads |
| `patient_id` | `uuid` | no | — | FK→none (cross-service ID, no DB FK); index | Identity `userId` of inviting Patient |
| `caregiver_email` | `text` | no | — | CHECK `caregiver_email = lower(caregiver_email)` | PII; invite address; normalized per LD-CARE-03 |
| `token_hash` | `text` | no | — | UNIQUE | SHA-256 hex of derived invite token (LD-CARE-02); raw token never stored |
| `status` | `text` | no | `'pending'` | CHECK `status IN ('pending','accepted','declined','expired','cancelled')` | Terminal states absorbing |
| `expires_at` | `timestamptz` | no | — | — | `created_at + 7 days` at insert (FR-CAR-001) |
| `resend_timestamps` | `timestamptz[]` | no | `'{}'` | — | Append-only resend times; cap = count within trailing 24 h ≤3 (HD-CARE-03, LD-CARE-03) |
| `created_at` | `timestamptz` | no | `now()` | — | — |
| `updated_at` | `timestamptz` | no | `now()` | — | Touched on every transition |
| `resolved_at` | `timestamptz` | yes | `NULL` | — | Set on terminal transition; audit only |

Indexes:

| Index | Columns | Type | Purpose |
|---|---|---|---|
| `care_link_invites_token_hash_key` | `token_hash` | btree UNIQUE | preview/accept/decline token lookup (§6 token routes) |
| `idx_invites_patient_status` | `(patient_id, status)` | btree | duplicate-pending guard + patient pending list |
| `idx_invites_email_status` | `(caregiver_email, status)` | btree | caregiver-side pending list + FR-CAR-002 checks |
| `idx_invites_status_expires` | `(status, expires_at)` | btree | sweep scan `status='pending' AND expires_at<=now` |

### 5.2 `care_links`

Purpose: Care Link aggregate — active/ended patient↔caregiver bonds (HLD §6.1). Owning unit: `infra-persistence/linksRepo` + `core-link`.

| Column | Type | Nullable | Default | Constraints | Notes |
|---|---|---|---|---|---|
| `id` | `uuid` | no | `gen_random_uuid()` | PK | `linkId` in DTOs/events |
| `patient_id` | `uuid` | no | — | — | Identity `userId` |
| `caregiver_id` | `uuid` | no | — | — | Identity `userId` |
| `caregiver_email` | `text` | no | — | CHECK lower | Email snapshot at accept (LD-CARE-09); enables FR-CAR-002b check without directory; email immutable upstream (LD-ID-15) so snapshot never stale |
| `status` | `text` | no | `'active'` | CHECK `status IN ('active','ended')` | `ended` = terminal, invisible to reads |
| `created_at` | `timestamptz` | no | `now()` | — | — |
| `ended_at` | `timestamptz` | yes | `NULL` | CHECK `(status='ended') = (ended_at IS NOT NULL)` | — |
| `ended_by` | `uuid` | yes | `NULL` | — | Identity `userId` of ending party; `AccountDeleted`-driven ends = deleted userId (HD-CARE-04) |

Constraints: partial UNIQUE index `uq_links_active_pair` on `(patient_id, caregiver_id) WHERE status='active'` — at most one active link per pair (FR-CAR-002/009 backstop).

Indexes:

| Index | Columns | Type | Purpose |
|---|---|---|---|
| `uq_links_active_pair` | `(patient_id, caregiver_id)` | btree UNIQUE partial `status='active'` | check-link lookup + duplicate-active guard |
| `idx_links_patient_status` | `(patient_id, status)` | btree | `GET /v1/care/links` patient side + `patients/{id}/links` |
| `idx_links_caregiver_status` | `(caregiver_id, status)` | btree | `GET /v1/care/links` caregiver side |
| `idx_links_active_email` | `(patient_id, caregiver_email)` | btree partial `status='active'` | FR-CAR-002b active-link-by-email check |

### 5.3 `outbox` (participation — columns owned by `@kiro-ai-bit/eventing`)

Service outbox table in `care_db`, created by package ensure-DDL at boot (`inherited:ticket-07`; LD-CARE-10 sibling of LD-ID-11). One row per published event inside the triggering write tx (§9); payload = envelope `{eventId, occurredAt}` + §7 field lists; publisher deletes row after successful `broker_db.events` insert.

### 5.4 `consumer_offsets`

Purpose: per-consumer `last_event_id` offset (ticket-07 mechanics). Owning unit: `infra-persistence/consumerOffsetsRepo`.

| Column | Type | Nullable | Default | Constraints | Notes |
|---|---|---|---|---|---|
| `consumer` | `text` | no | — | PK, CHECK `consumer IN ('account-deleted')` | Consumer name; extensible by CHECK amendment if subscriptions grow |
| `last_event_id` | `bigint` | no | `0` | — | Advances only after successful processing (offset-after-success) |

Dedupe: redelivery safety = atomic reaction tx + terminal-state guards + monotonic offset (HLD §8.2 idempotent-consumer statement); no `processed_events` table needed at this event volume.

### 5.5 Migration & seed plan

| Step | Intent | Ordering |
|---|---|---|
| `0001-care-aggregates` | create `care_link_invites`, `care_links` + indexes/constraints | first |
| `0002-consumer-offsets` | create `consumer_offsets` | after 0001 |
| `0003-outbox` | `@kiro-ai-bit/eventing` ensure-DDL at boot (not a drizzle migration) | runtime |

Seed data: none — all behavior is request/event driven.

## 6. API endpoint realization

Error envelope (all endpoints): `{ "error": { "code": <code>, "message": <string>, "requestId": <string> } }` — LD-CARE-07. Middleware order (fixed, §4.3 backend profile): `request-id → rate-limit → authN (user-JWT or service-JWT per surface) → Zod DTO validation → handler → error mapping`. Validation split: Fastify JSON-schema/Zod at WebAPI for transport shape; Core re-asserts domain invariants (§8); DB constraints ultimate guard.

### POST /v1/care/links/invites

Auth: patient session (role=`Patient` enforced Core-side → 403 otherwise). Rate class: auth-write.

Request body:

| Field | Type | Req | Constraints/Default | Notes |
|---|---|---|---|---|
| `caregiverEmail` | string | yes | valid email ≤254, normalized lowercase (LD-CARE-03) | PII |

Response (201): `{inviteId: uuid, caregiverEmail: string, expiresAt: ISO-8601, status: "pending"}`

Errors: `VALIDATION_FAILED` 400, `UNAUTHORIZED` 401, `FORBIDDEN` 403 (non-Patient role), `CONFLICT` 409 (pending invite same patient+email OR active link same patient+`caregiver_email` — FR-CAR-002), `RATE_LIMITED` 429, `INTERNAL` 500. Idempotency: natural dup-guard (§14).

### GET /v1/care/invites/{token}

Auth: none (public; token = locator). Rate class: public 30/min/IP.

Path param `token`: string, required, opaque.

Response (200): `{patientDisplayName: string, expiresAt: ISO-8601}` — directory-resolved displayName (FR-CAR-006).

Errors: uniform `NOT_FOUND` 404 for unknown/expired/accepted/declined/cancelled/malformed token (FR-CAR-007 — no state enumeration); request-time expiry transition runs before the dead-check (§8.3). `DEPENDENCY_UNAVAILABLE` 503 on directory cache-miss + Identity down (HD-CARE-06); `RATE_LIMITED` 429.

### POST /v1/care/invites/{token}/accept

Auth: Caregiver session. Rate class: auth-write.

Path param `token`: string. Body: none.

Response (201): `{linkId: uuid, patientId: uuid, caregiverId: uuid, createdAt: ISO-8601}`

Pre-tx (HD-CARE-05): token→invite pending+unexpired → `getDirectoryEntry(actor.sub)` role=Caregiver + email==`caregiver_email` → `getDirectoryEntry(invite.patient_id)` exists. Tx (§9): invite→accepted + `createLinkForAccept` + outbox `CareLinkCreated`. Errors: `UNAUTHORIZED` 401, `FORBIDDEN` 403 (role/email mismatch), `NOT_FOUND` 404 (dead token), `CONFLICT` 409 (patient deleted FR-CAR-012 / active pair exists), `DEPENDENCY_UNAVAILABLE` 503, `RATE_LIMITED` 429.

### POST /v1/care/invites/{token}/decline

Auth: Caregiver session, same authz as accept. Rate class: auth-write. Body: none.

Response (200): `{inviteId: uuid, status: "declined"}`

Tx: invite→declined + outbox `CareLinkInviteDeclined {inviteId, patientId, caregiverId=actor.sub}`. Errors: same classes as accept minus link-creation conflicts.

### POST /v1/care/invites/{id}/resend

Auth: inviting Patient session (`invite.patient_id == actor.sub`). Rate class: auth-write.

Path param `id`: uuid. Body: none.

Response (200): `{inviteId: uuid, expiresAt: ISO-8601}` — same invite, same `inviteLink` recomputed via `deriveInviteToken` (LD-CARE-02).

Tx: append `now()` to `resend_timestamps` + outbox `CareLinkInviteCreated` (identical payload). Cap: count timestamps within trailing 24 h ≥3 → `CONFLICT` 409 (FR-CAR-015b). Errors: `NOT_FOUND` 404 (unknown/not-owner/non-pending — uniform for non-owner per FR-CAR-017), `CONFLICT` 409 cap, `FORBIDDEN` 403 wrong party where distinguishable, `RATE_LIMITED` 429.

### POST /v1/care/invites/{id}/cancel

Auth: inviting Patient session. Rate class: auth-write.

Response (200): `{inviteId: uuid, status: "cancelled"}`

Tx: invite→cancelled; NO event (FR-CAR-016). Errors: `NOT_FOUND` 404, `CONFLICT` 409 non-pending, `FORBIDDEN` 403, `RATE_LIMITED` 429.

### GET /v1/care/invites

Auth: any session. Rate class: auth-read.

Response (200): `{invites: [{inviteId, direction: "sent"|"received", counterpartyEmail?: string, counterpartyDisplayName?: string, expiresAt, createdAt}]}` — pending only, caller-scoped (FR-CAR-028). Patient side: `sent` rows carry stored `caregiver_email` (no directory call). Caregiver side: `received` rows carry `patientDisplayName` via `getDirectoryEntry(patient_id)` (directory-dependent → 503 on cache-miss+down, HD-CARE-06).

### GET /v1/care/links

Auth: any session. Rate class: auth-read.

Response (200): `{links: [{linkId, direction: "as-patient"|"as-caregiver", counterpart: {userId, displayName}, createdAt}]}` — active only, both directions (FR-CAR-021). Directory-dependent (counterpart displayName) → `DEPENDENCY_UNAVAILABLE` 503 on cache-miss+down.

### POST /v1/care/links/{id}/end

Auth: either-party session (`link.patient_id==sub OR caregiver_id==sub`). Rate class: auth-write.

Response (200): `{linkId: uuid, status: "ended", endedAt: ISO-8601}`

Tx: link→ended (`ended_at`, `ended_by=sub`) + outbox `CareLinkEnded {linkId, patientId, caregiverId, endedBy=sub}`. Errors: `NOT_FOUND` 404 unknown, `CONFLICT` 409 already-ended, `FORBIDDEN` 403 non-party, `RATE_LIMITED` 429.

### GET /v1/care/check-link?patientId=&caregiverId= (internal)

Auth: service JWT `aud=medo-care` only (`serviceAuthGuard`). Rate class: internal-exempt.

Query params: `patientId` uuid req, `caregiverId` uuid req.

Response (200): `{active: boolean}` — live `care_db` read, NEVER cached (FR-CAR-023; LD-CARE-11).

Errors: `UNAUTHORIZED` 401/`FORBIDDEN` 403 bad/missing/wrong-aud token, `VALIDATION_FAILED` 400, `DEPENDENCY_UNAVAILABLE` 503 on `care_db` failure (fail-closed — callers deny).

### GET /v1/care/patients/{id}/links (internal)

Auth: service JWT `aud=medo-care`. Rate class: internal-exempt.

Path param `id`: uuid (patientId).

Response (200): `{links: [{linkId: uuid, caregiverId: uuid}]}` — active only (FR-CAR-024; catalog payload minimal).

Errors: same auth/validation classes; `DEPENDENCY_UNAVAILABLE` 503.

### Platform surface

`GET /health` → 200 `{status:"ok"}` (public). `GET /ready` → 200 `{status:"ready"}` or 503 — deps: `care_db` ping + `broker_db` ping (HLD §10.2). `GET /metrics` → Prometheus text, service-JWT gated (internal-exempt).

### Backend profile §4.3 bindings

Fastify schema-first registration: zod schemas from `@kiro-ai-bit/contracts` (public DTOs authored here per ticket-03) compiled via `fastify-type-provider-zod`; Core re-validates domain invariants. Error handler = `webapi-authn/errorHandler` single mapping point (§14). `/health` `/ready` `/metrics` are contract surface specified above.

## 7. Event realization

### Published events

All five produced by `infra-persistence/outboxWriter` inside the triggering write tx; envelope `{eventId, occurredAt}` added by `@kiro-ai-bit/eventing`. Ordering: none offered/required — consumers tolerate any order (HLD §8.1).

| Event | Payload fields (verbatim catalog) | Producing unit/tx | Ordering |
|---|---|---|---|
| `CareLinkInviteCreated` | `{inviteId: uuid, patientId: uuid, caregiverEmail: string, inviteLink: string, expiresAt: ISO-8601}` | `core-invite/createInvite` + `resendInvite` tx (§9) | none; republished identical on resend |
| `CareLinkInviteDeclined` | `{inviteId: uuid, patientId: uuid, caregiverId: uuid}` | `core-invite/declineInvite` tx | none |
| `CareLinkInviteExpired` | `{inviteId: uuid, patientId: uuid}` | `core-invite/expireInviteIfDue` tx (request-time or sweep) | none; exactly once via status guard |
| `CareLinkCreated` | `{linkId: uuid, patientId: uuid, caregiverId: uuid}` | `core-invite/acceptInvite` tx | none |
| `CareLinkEnded` | `{linkId: uuid, patientId: uuid, caregiverId: uuid, endedBy: uuid}` | `core-link/endLink` tx; `app-account-deletion-consumer` tx (one per link) | none |

`inviteLink` = `buildInviteLink(deriveInviteToken(inviteId, INVITE_TOKEN_SECRET), INVITE_LINK_BASE)` (LD-CARE-02/05). Raw token appears ONLY here — never logs/metrics/other events.

### Consumed events

| Event | Consumer unit | Dedupe guard | Offset/retry |
|---|---|---|---|
| `AccountDeleted` | `infra-eventing/startAccountDeletedConsumer` → `app-account-deletion-consumer/handleAccountDeleted` | terminal-state guards + atomic tx + `consumer_offsets.last_event_id` advance-after-success | sequential in-order; 5 attempts → `broker_db.dead_letters`; manual replay |

Consumer dispatch table: `| AccountDeleted | handleAccountDeleted | links/invites already terminal → no new events | offset advances post-commit |`. Skip-non-subscribed: consumer filters `eventType='AccountDeleted'` only.

### Explicit none-statements

- Publishes exactly the five catalog events; cancel emits none (FR-CAR-016); accept emits `CareLinkCreated` only (no `InviteAccepted`).
- Consumes `AccountDeleted` only per catalog; **no `ProfileChanged` subscription** — directory cache relies on 60 s TTL + `AccountDeleted` invalidation (LD-CARE-06; HLD §6.3 wording noted in OQ-LLD-CARE-01, non-blocking — email immutable upstream so only displayName freshness is TTL-bounded).

### @kiro-ai-bit/eventing bindings

- `ensureSchema(db)` — boot step 6 (`infra-eventing/ensureEventingSchema`).
- `createPublisherWorker({sourceTable:'outbox', target:'broker_db.events', pollIntervalMs:5000})` — capability-level signature; package owns drain/batch/delete-after-publish.
- `createConsumerWorker({events:'broker_db.events', consumer:'account-deleted', offsetTable:'consumer_offsets', dispatch})` — sequential poll, offset-after-success, 5 attempts → `dead_letters`.
- Envelope/zod schemas imported for the five published + one consumed event; event names verbatim PascalCase.

## 8. Algorithms and business-rule logic

Pseudocode dialect: intent-level steps, named §4 units, explicit ordering/error branches. Invariants → enforcement point listed per behavior.

### 8.1 Invite creation (`core-invite/createInvite`)

```
input: {caregiverEmail}, actor (Patient session)
email = normalizeEmail(caregiverEmail)            # trim+lowercase, LD-CARE-03
tx begin:
  if invitesRepo.existsPending(patient_id=actor.sub, caregiver_email=email): throw Conflict
  if linksRepo.findActiveByEmail(patient_id=actor.sub, caregiver_email=email): throw Conflict   # FR-CAR-002b, LD-CARE-09
  invite = invitesRepo.insert({patient_id: actor.sub, caregiver_email: email,
             token_hash: hashInviteToken(deriveInviteToken(<newId>, secret)),
             status:'pending', expires_at: now()+7d, resend_timestamps:[]})
  # token_hash computed post-insert-id: insert returns id → derive → update token_hash same tx
  outboxWriter.appendOutbox(tx, CareLinkInviteCreated{inviteId, patientId, caregiverEmail:email,
             inviteLink: buildInviteLink(rawToken), expiresAt})
tx commit → 201 DTO
```

Invariants: one pending invite per (patient,email) — enforced by guard + `idx_invites_patient_status`; no active link same patient+email — `idx_links_active_email`; token never stored raw — `token_hash` only.

### 8.2 Invite preview (`core-invite/previewInvite`)

```
input: rawToken
invite = invitesRepo.findByTokenHash(hashInviteToken(rawToken))
if !invite or invite.status != 'pending': throw NotFoundUniform            # FR-CAR-007
if invite.expires_at <= now(): expireInviteIfDue(invite.id, tx); throw NotFoundUniform   # FR-CAR-004
directory = getDirectoryEntry(invite.patient_id)                            # cached 60s
displayName = directory?.displayName ?? throw DependencyUnavailable        # HD-CARE-06 fail-closed
return {patientDisplayName: displayName, expiresAt: invite.expires_at}
```

### 8.3 Request-time expiry (`core-invite/expireInviteIfDue`)

```
input: inviteId, tx
guard: UPDATE care_link_invites SET status='expired', resolved_at=now(), updated_at=now()
       WHERE id=inviteId AND status='pending' AND expires_at <= now() RETURNING *
if row returned: outboxWriter.appendOutbox(tx, CareLinkInviteExpired{inviteId, patientId})
return row != null    # false → already terminal/expired → exactly-once guaranteed by status guard
```

Used by preview/accept/decline/resend/cancel paths and the sweep — one code path, one event, once.

### 8.4 Accept (`core-invite/acceptInvite`) — FIG-CARE-04-2 realization

```
pre-tx (HD-CARE-05 — all peer reads outside tx):
  invite = resolveByToken(rawToken)  # pending + unexpired else expire+404
  me = getDirectoryEntry(actor.sub); require me.role=='Caregiver' and lower(me.email)==invite.caregiver_email else Forbidden
  patient = getDirectoryEntry(invite.patient_id); if !patient throw Conflict(ORPHANED_INVITE)   # FR-CAR-012
tx:
  transitionInvite(invite.id, 'pending'→'accepted')  # atomic guard; lost race → NotFound
  link = createLinkForAccept(tx, invite.patient_id, actor.sub, invite.caregiver_email)
       # partial-unique (patient_id,caregiver_id) active violation → Conflict
  outboxWriter.appendOutbox(tx, CareLinkCreated{linkId, patientId, caregiverId:actor.sub})
commit → 201 {linkId, patientId, caregiverId, createdAt}
```

Decline mirrors accept minus link creation; emits `CareLinkInviteDeclined` with `caregiverId=actor.sub`.

### 8.5 Resend cap (`core-invite/resendInvite`)

```
invite = invitesRepo.findById(id); require invite.patient_id==actor.sub and status=='pending' and expires_at>now()
window = resend_timestamps.filter(t => t > now()-24h)
if window.length >= 3: throw Conflict                                        # FR-CAR-015b, HD-CARE-03
tx: appendResendTimestamp(invite.id, now()) + outbox CareLinkInviteCreated(same payload, same inviteLink)
```

Initial send is not counted — `resend_timestamps` only ever holds resend times.

### 8.6 Link end (`core-link/endLink`)

```
link = linksRepo.findById(id); !link → NotFound; link.status=='ended' → Conflict(no dup event)
require actor.sub in {link.patient_id, link.caregiver_id} else Forbidden
tx: UPDATE links SET status='ended', ended_at=now(), ended_by=actor.sub WHERE id=link.id AND status='active'
    outbox CareLinkEnded{linkId, patientId, caregiverId, endedBy: actor.sub}
```

### 8.7 `AccountDeleted` reaction (`app-account-deletion-consumer/handleAccountDeleted`) — FIG-CARE-04-4 realization, single tx (HD-CARE-04/LD-CARE-08)

```
event: {userId}
tx:
  links = linksRepo.findInvolvingUser(userId) where status='active'   # patient OR caregiver side
  for each link: outboxWriter.appendOutbox(tx, CareLinkEnded{..., endedBy: userId})
  invitesRepo.cancelPendingForPatient(tx, userId)                      # status→'cancelled', silent
  linksRepo.deleteInvolvingUser(tx, userId); invitesRepo.deleteByPatientId(tx, userId)  # purge post-outbox
commit; consumer advances last_event_id
```

Idempotency: re-run finds no active links/pending invites → zero new outbox rows. `endedBy`=deleted userId (OQ-CAR-03 resolved HD-CARE-04).

### 8.8 `invite-expiry-sweep` tick (`app-invite-expiry-sweep/inviteExpirySweepTick`)

```
rows = invitesRepo.findPendingExpired(now)   # status='pending' AND expires_at<=now, idx_invites_status_expires
for each invite: tx { expireInviteIfDue(invite.id, tx) }   # per-invite tx — status guard = exactly-once
return {expired: count}
```

Failure: stateless tick — log+Sentry+next tick; request-time enforcement (FR-CAR-004) means correctness never depends on the job.

### 8.9 Directory cache (`infra-identity-client/directoryCache`)

```
get(userId): entry = map.get(userId); if entry && entry.expiresAt > now() return entry.dto; else miss
set(userId, dto): map.set(userId, {dto, expiresAt: now()+DIRECTORY_CACHE_TTL_MS})
invalidate(userId): map.delete(userId)   # bound to AccountDeleted consumer event {userId}
```

Stale-serve: none — miss + Identity down → `DEPENDENCY_UNAVAILABLE` (HD-CARE-06). `ProfileChanged` invalidation NOT subscribed (OQ-LLD-CARE-01): email immutable → only displayName can stale ≤60 s, accepted window.

### 8.10 Invariants → enforcement-point list

| Invariant | Enforcement |
|---|---|
| Invite token single-use; dead on any terminal state | `transitionInvite` guarded UPDATE + `token_hash` lookup + status check (§8.2–8.5) |
| At most one pending invite per (patient,email) | `createInvite` guard + `idx_invites_patient_status` |
| At most one active link per (patient,caregiver) | `uq_links_active_pair` partial unique + `createLinkForAccept` conflict mapping |
| No active link same patient+invite-email at create | `findActiveByEmail` + `idx_links_active_email` + `caregiver_email` snapshot (LD-CARE-09) |
| `CareLinkInviteExpired` exactly once per invite | status-guard UPDATE in `expireInviteIfDue` (§8.3) |
| `check-link` never serves cached/stale state | direct `linksRepo` read per call; no cache unit exists (FR-CAR-023) |
| Ended links invisible to all reads | every list/check query filters `status='active'` |
| `AccountDeleted` reaction atomic + idempotent | single tx (§8.7) + terminal guards + offset-after-success |
| Peer calls never inside tx | §9 — all directory/JWT calls pre-tx (HD-CARE-05) |
| Raw invite token never persisted/logged | `token_hash` column only; `inviteLink` only in event payload (§10.6 HLD) |

FIG-CARE-02: invite state machine

```mermaid
stateDiagram-v2
    [*] --> pending: createInvite
    pending --> accepted: acceptInvite (session+email match)
    pending --> declined: declineInvite
    pending --> expired: expireInviteIfDue (request-time or sweep)
    pending --> cancelled: cancelInvite / AccountDeleted(patient)
    accepted --> [*]
    declined --> [*]: fresh-cycle re-invite allowed
    expired --> [*]: fresh-cycle re-invite allowed
    cancelled --> [*]: fresh-cycle re-invite allowed
```

FIG-CARE-03: link state machine

```mermaid
stateDiagram-v2
    [*] --> active: acceptInvite → createLinkForAccept
    active --> ended: endLink (either party) / AccountDeleted
    ended --> [*]: retained until AccountDeleted purge
```

## 9. Transaction boundaries and consistency

| Write path | Tx boundary contents | Outbox rows same-tx | Peer calls (outside tx) | Commit/rollback | Idempotency guard |
|---|---|---|---|---|---|
| `POST /v1/care/links/invites` | invite insert (+token_hash update) | `CareLinkInviteCreated` ×1 | none (directory-free, HD-CARE-06) | rollback → no invite/event | dup pending/active guards → 409 |
| `POST .../invites/{token}/accept` | invite→accepted + link insert | `CareLinkCreated` ×1 | directory reads pre-tx | rollback → invite stays pending | token single-use + pair unique |
| `POST .../invites/{token}/decline` | invite→declined | `CareLinkInviteDeclined` ×1 | directory reads pre-tx | rollback → stays pending | token single-use |
| `POST .../invites/{id}/resend` | resend_timestamps append | `CareLinkInviteCreated` ×1 (same payload) | none | rollback → no append/event | cap window + pending guard |
| `POST .../invites/{id}/cancel` | invite→cancelled | none (silent) | none | rollback → stays pending | terminal-state absorbing |
| `expireInviteIfDue` (any path) | invite→expired | `CareLinkInviteExpired` ×1 | none | rollback → stays pending | `WHERE status='pending'` guard |
| `invite-expiry-sweep` tick | per-invite expiry tx (N txs) | per invite ×1 | none | per-invite rollback isolated | status guard |
| `POST /v1/care/links/{id}/end` | link→ended | `CareLinkEnded` ×1 | none | rollback → stays active | `WHERE status='active'` + terminal reject |
| `handleAccountDeleted` | link ends + invite cancels + row purges | `CareLinkEnded` ×N (one per link) | none | atomic — all-or-nothing | terminal guards; offset-after-success |

Isolation/locking: all guards are conditional UPDATEs (`WHERE status=…`) — row-lock serialization makes concurrent accept/resend/expiry safe without explicit `FOR UPDATE`. `uq_links_active_pair` resolves accept races at constraint level → mapped to 409.

## 10. Scheduled jobs and background processing

| Job | Cadence | Unit | Reads | Writes | Events | Failure | Metric |
|---|---|---|---|---|---|---|---|
| `invite-expiry-sweep` | `7 * * * *` (hourly :07, verbatim `scheduled-jobs.md#care-service`) | `app-invite-expiry-sweep/inviteExpirySweepTick` | `care_link_invites` pending+expired | status→expired per invite | `CareLinkInviteExpired` per invite | stateless tick: log+Sentry+next tick | `medo_care_job_runs_total{job="invite-expiry-sweep",result}` |

No other jobs — request-time expiry is not a job (HLD §15). Single instance → no job lock needed (`inherited:ticket-02`).

### Worker loops

- **Publisher** (`infra-eventing/startPublisherWorker`): poll `care_db.outbox` every 5 s, drain batch → insert `broker_db.events` → delete outbox rows post-publish; package-managed retry; shutdown = stop polling, in-flight tx completes.
- **Consumer** (`startAccountDeletedConsumer`): sequential in-order poll of `broker_db.events`; filter `AccountDeleted`; per event: dispatch → `handleAccountDeleted` tx → advance `consumer_offsets.last_event_id` only after commit; 5 failed attempts → `dead_letters`; manual replay owner for purge = Notification `broker-watchdog` (`scheduled-jobs.md#platform-level`).

## 11. Integration clients and cross-service calls

| Contract | Client unit | Auth | Timeout/retry (cite) | Cache | Failure binding |
|---|---|---|---|---|---|
| `GET /v1/users/{id}` (Identity internal REST) | `infra-identity-client/identityDirectoryClient.get` | service-JWT `iss=medo-care`, `aud=medo-identity`, 5-min per call (`inherited:ticket-06`) | 3 s timeout + 1 retry/200 ms (`platform-quality-baseline.md#resilience-defaults` internal REST) | `directoryCache` 60 s TTL + `AccountDeleted` invalidation (LD-CARE-06) | cache miss + Identity down → `DEPENDENCY_UNAVAILABLE` 503 on directory-dependent routes only (HD-CARE-06) |
| `GET /.well-known/jwks.json` (Identity platform surface) | `infra-identity-client/jwksCache.get` | none (public JWKS) | fetch on miss/unknown-kid; cache 300 s | in-process JWKS cache | JWKS fetch failure → user-auth routes 503; cached set serves until refresh |

Base URLs: `IDENTITY_SERVICE_URL` (compose DNS `http://identity:3000`), `IDENTITY_JWKS_URL` derived/env — values per `medo-infra` compose, cited not decided.

### Inbound internal surface verification spec

`check-link` + `patients/{id}/links`: `serviceAuthGuard` verifies service JWT — `iss` ∈ known peers (`medo-identity|medo-medicine|medo-schedule-dose|medo-notification|medo-gamification`), `aud='medo-care'`, `exp` valid, signature vs `SERVICE_PUBLIC_KEYS` static config (`inherited:ticket-06`). Defense-in-depth: routes absent from Caddy public table (404 at edge — `inherited:ticket-05`) AND independently JWT-gated. Caller expectation: per-call 5-min tokens; user JWTs/anonymous rejected (FR-CAR-025).

### JWKS verification unit

Care verifies USER JWTs (it issues none): `webapi-authn/verifyUserJwt` + `infra-identity-client/jwksCache` — local `jose.jwtVerify` against cached JWKS; unknown `kid` triggers one refetch then 401; rotation tolerance = JWKS overlap window per Identity LD-ID-08. Key-rotation edge: cached set may lag ≤300 s — bounded by 25-min token TTL, accepted.

## 12. Shared packages and platform bindings

| Package/mechanism | API surface used | Init point | Config keys |
|---|---|---|---|
| `@kiro-ai-bit/eventing` | `ensureSchema`, `createPublisherWorker`, `createConsumerWorker`, `EventEnvelope`, event zod schemas | `infra-eventing` bootstrap step 6 | `DATABASE_URL`, `BROKER_DATABASE_URL` |
| `@kiro-ai-bit/rate-limit` | `registerRateLimit(app, classes)` plugin | `webapi-rate-limit` bootstrap step 3 | class defaults (`inherited:ticket-09`) |
| `@kiro-ai-bit/contracts` | zod DTO schemas for all 10 public routes (authored here, ticket-03) | `WebAPI/*` route registration | — |
| `fastify-type-provider-zod` | `validatorCompiler`/`serializerCompiler` | bootstrap step 5 | — |
| `jose` | `jwtVerify`, `SignJWT`, `createRemoteJWKSet`/local JWKS verify, `createHmac` | `webapi-authn`, `infra-identity-client` | key envs §13 |
| `drizzle-orm` + `drizzle-kit` | schema, query builder, migrations | `infra-persistence` | `DATABASE_URL` |
| `node-cron` | `schedule('7 * * * *', fn)` | `app-invite-expiry-sweep` bootstrap step 7 | cron verbatim |
| `pino` | Fastify `logger:true` | bootstrap step 1 | `LOG_LEVEL` |
| `@sentry/node` | `Sentry.init`, `captureException` | bootstrap step 1 | `SENTRY_DSN` |
| `@kiro-ai-bit/eslint-config`, `tsconfig`, `test-utils` | dev/tooling | repo config | — |

Pinning: exact semver + committed lockfile (`inherited:ticket-02`); `npm link` dev hatch only.

### Rate-limit route-class table

| Route group | Class | Override? |
|---|---|---|
| `GET /v1/care/invites/{token}` | public 30/min/IP | no |
| `POST /v1/care/links/invites`, `.../accept`, `.../decline`, `.../resend`, `.../cancel`, `POST /v1/care/links/{id}/end` | auth-write 60/min/userId | no |
| `GET /v1/care/invites`, `GET /v1/care/links` | auth-read 300/min/userId | no |
| `GET /v1/care/check-link`, `GET /v1/care/patients/{id}/links`, `/ready`, `/metrics` | internal-exempt (service-JWT) | n/a |
| `/health` | public 30/min/IP | no |

Keying: session routes on JWT `sub`; public on `request.ip`; business caps (resend 3/24h) are invite state, not rate-limit counters (HLD §10.4).

### Observability binding

- Logs: Pino JSON `service="care"`, `requestId`/`eventId` correlation; NEVER log raw invite tokens, `inviteLink` values, or `caregiverEmail` beyond event-contract need (HLD §10.6).
- `/metrics` deltas (HLD §10.2/PRD NFR-CAR-06): `medo_care_invites_total{action="created|accepted|declined|expired|cancelled|resend_rejected"}`, `medo_care_links_total{action="created|ended"}`, `medo_care_checklink_calls_total{result="active|inactive"}`, `medo_care_job_runs_total`, `medo_care_accountdeleted_processed_total`, `medo_care_outbox_backlog`, `medo_care_broker_lag_seconds`, `medo_care_dead_letters` + fixed RED set.
- `/ready` deps: `care_db` + `broker_db` pings. Sentry project `medo-care`, `SENTRY_DSN`.

## 13. Configuration, secrets and environment

| Var | Consumer unit | Purpose | Local source | Prod source | Required? |
|---|---|---|---|---|---|
| `DATABASE_URL` | `infra-persistence/db` | `care_db` DSN (own user) | `.env` | SSM `/medo/prod/care/DATABASE_URL` | yes |
| `BROKER_DATABASE_URL` | `infra-eventing` | `broker_db` DSN | `.env` | SSM `/medo/prod/care/BROKER_DATABASE_URL` | yes |
| `SERVICE_PRIVATE_KEY` | `infra-identity-client/mintServiceToken` | Service-JWT signing key | `.env` | SSM `/medo/prod/care/SERVICE_PRIVATE_KEY` | yes |
| `SERVICE_PUBLIC_KEYS` | `webapi-authn/verifyServiceJwt` | Peer public keys `{iss: jwk}` | `.env` | SSM `/medo/prod/care/SERVICE_PUBLIC_KEYS` | yes |
| `IDENTITY_SERVICE_URL` | `infra-identity-client` | Identity base URL | `.env` | SSM `/medo/prod/care/IDENTITY_SERVICE_URL` | yes |
| `IDENTITY_JWKS_URL` | `infra-identity-client/jwksCache` | Identity JWKS endpoint | `.env` | SSM `/medo/prod/care/IDENTITY_JWKS_URL` | yes |
| `INVITE_TOKEN_SECRET` | `core-tokens/deriveInviteToken` | HMAC secret for invite token derivation | `.env` | SSM `/medo/prod/care/INVITE_TOKEN_SECRET` | yes |
| `INVITE_LINK_BASE` | `core-tokens/buildInviteLink` | Link prefix `https://app.simmaps.com/invite/` | `.env` | SSM `/medo/prod/care/INVITE_LINK_BASE` | yes |
| `SENTRY_DSN` | bootstrap | Sentry `medo-care` | `.env` | SSM `/medo/prod/care/SENTRY_DSN` | yes |
| `PORT` / `NODE_ENV` / `LOG_LEVEL` | bootstrap | listen/env/log | `.env`/compose | compose/SSM | yes/yes/no |

Service identity: `care` container, port per `medo-infra` compose; `api.simmaps.com` public edge (Caddy). Env validation: `bootstrap/loadConfig` zod fail-fast (LD-CARE-10). Per-env deltas: local `.env`+compose; prod SSM; no `VITE_` vars.

## 14. Error handling, idempotency and failure paths

### Error taxonomy

Envelope `{error:{code,message,requestId}}` (LD-CARE-07). Code registry: `VALIDATION_FAILED` 400, `UNAUTHORIZED` 401, `FORBIDDEN` 403, `NOT_FOUND` 404, `CONFLICT` 409, `RATE_LIMITED` 429+`Retry-After`, `DEPENDENCY_UNAVAILABLE` 503, `INTERNAL` 500. Invite dead-token uniformity: ALL dead classes → `NOT_FOUND` 404 identical body (FR-CAR-007). Mapping: `AuthError`→status+code; zod→400; `ConflictError`→409; `NotFoundError`→404; `DependencyError`→503; unknown→500+Sentry. Single point `webapi-authn/errorHandler`.

### Failure rows (baseline citations)

| Unit/Route/Job | Failure mode | Response/behavior | Retry? | Observability |
|---|---|---|---|---|
| Any route → `care_db` | timeout/unavailable (5 s fast-fail) | 503 JSON; check-link fails closed (callers deny) | client retry | log `db_error`, Sentry, `/ready` dep fails |
| `GET /v1/users/{id}` on cache miss | timeout/error (3 s + 1 retry) | directory-dependent routes → 503 `DEPENDENCY_UNAVAILABLE`; directory-free routes unaffected (HD-CARE-06) | client retry | log `directory_failed`, metric |
| Directory cache hit but Identity down | stale ≤60 s entry served | proceed normally — TTL is the bound | n/a | none (accepted) |
| JWKS fetch failure | Identity JWKS unreachable | user-auth routes 503; cached JWKS serves ≤300 s | next request refetch | log `jwks_fetch_failed`, Sentry |
| Outbox publisher → `broker_db` | unavailable | domain writes commit; outbox persists; 5 attempts → `dead_letters` | package-managed | backlog/lag/dead-letter gauges |
| `AccountDeleted` consumer | crash mid-batch | offset not advanced → redelivery; atomic tx → all-or-nothing | package retry → dead_letters | `accountdeleted_processed_total`, consumer lag |
| `invite-expiry-sweep` tick | DB error | log+Sentry+next tick; request-time expiry still enforces | next tick | `job_runs_total{result="fail"}` |
| Token routes malformed input | bad UUID/token shape | 404 uniform (token) / 400 (uuid params) | n/a | none |
| Concurrent accept/resend/expiry | status race | conditional UPDATE guard → one winner; loser → 404/409 | n/a | none |

### Idempotency mechanics (concrete)

| Command | Mechanism | Replay behavior |
|---|---|---|
| invite create | pending-invite guard + active-email guard | retry → 409 |
| accept/decline | token single-use via guarded transition | replay → 404 |
| resend | pending guard + cap window | repeat within cap → new outbox row same payload (accepted: Notification dedupes by inviteId+eventId) |
| cancel/end | terminal-state absorbing | repeat → 409/404, no dup event |
| expiry transition | `WHERE status='pending'` | repeat → no-op, no dup event |
| `AccountDeleted` | atomic tx + terminal guards + offset-after-success | redelivery → zero new events |

### Consumer failure path

Poison `AccountDeleted` (e.g., schema-valid but unexpected): handler throws → offset NOT advanced → package retries 5× → `broker_db.dead_letters`; fields per `@kiro-ai-bit/eventing` contract. Manual replay = ops action; purge watchdog = Notification `broker-watchdog` (sole writer, `scheduled-jobs.md#platform-level`).

## 15. Test strategy

Vitest + Fastify `app.inject()` (backend, ticket-01); `tests/{unit,integration,contract,e2e}`.

| Module/unit | Test scope | Cases (invariant → cases) | Fixtures |
|---|---|---|---|
| `core-tokens` | unit | derive deterministic per inviteId+secret; hash stable; buildInviteLink shape; different inviteId → different token | fixed secret/inviteIds |
| `core-invite/createInvite` | unit+integration | valid → invite+outbox same tx; dup pending → 409; active-email link → 409; email normalization; non-Patient → 403 | seeded invites/links |
| `previewInvite` + `expireInviteIfDue` | integration | live token → displayName+expiry; dead classes → uniform 404; past-expiry → transition+event once; directory down+miss → 503 | invites at boundary times, injected Clock, Identity stub |
| `acceptInvite`/`declineInvite` | integration | happy → link+event; wrong role/email → 403 no state; dead token → 404; patient deleted → 409; replay → 404; directory down → 503 | directory stub entries |
| `resendInvite`/`cancelInvite`/`listInvites` | integration | cap 3 ok / 4th → 409; same inviteLink republished; cancel silent no event; caller-scoped lists both directions; caregiver displayName resolution | invites with timestamp arrays |
| `core-link` (list/end/check/inventory) | integration | end either party → event+endedBy; non-party → 403; repeat → 409; ended absent from lists; check-link live active/inactive; pair-unique race → 409 | links seeded |
| `app-account-deletion-consumer` | integration | links both directions end + N events; pending invites cancelled+purged; rows purged; redelivery → no new events; offset advances post-commit | AccountDeleted events, seeded graph |
| `invite-expiry-sweep` | integration | expired pending → expired+event once; future pending untouched; injected clock | invites boundary |
| `infra-persistence` repos | integration | CRUD, unique violations, guarded transitions, offset advance | test `care_db` |
| `infra-identity-client` | integration | cache hit/miss/TTL/invalidate; service-JWT claims; JWKS cache+refetch | fetch stub, test JWKs |
| `infra-eventing` | integration | outbox→broker_db insert; delete-after-publish; consumer offset-after-success; dead_letters path | real `broker_db` test DB |
| All §6 routes | contract | schema conformance; authZ matrix (public/session/service-JWT/anon); error codes; 429+Retry-After; uniform dead-token shape | `app.inject` harness |
| Cross-module flows | e2e (Playwright golden-path) | invite→preview→accept→check-link→end; decline→re-invite fresh cycle; AccountDeleted cascade | compose.e2e stack |

Test-double policy: Identity stubbed at contract boundary (`identityDirectoryClient` fake — never internals); `broker_db` REAL in integration; Resend/Web Push/R2 = N/A; time via injected `Clock` (sweep + expiry + cache TTL tests); `INVITE_TOKEN_SECRET` fixed test value. Invariant coverage: every §8.10 invariant → ≥1 case above; every §6 route → contract tests; every §14 failure row → failure case. Harness: Vitest projects `unit|integration|contract`; Playwright in `medo-infra` `compose.e2e.yml`.

## 16. Design decisions register

### LD-CARE-01: TypeScript import conventions

- Status: accepted
- Context: §3.1 requires import conventions as rules; sibling LLD fixed pattern.
- Options: (a) relative imports — rejected (fragile deep trees); (b) layer path aliases — chosen.
- Decision: aliases `@core/*`, `@application/*`, `@infrastructure/*`, `@webapi/*` via `@kiro-ai-bit/tsconfig`; ESLint boundary rule enforces direction.
- Rationale: identical to LD-ID-01 — sibling consistency (§6.3).
- Consequences: tsconfig alias block + lint rule in repo.
- Inherited: no (sibling-consistent)
- Links: §3.1, LD-ID-01

### LD-CARE-02: Invite token derivation mechanism

- Status: accepted
- Context: HD-CARE-02 fixed opaque+hashed+single-use; FR-CAR-015 requires resend to republish the SAME `inviteLink`; FR-CAR-005 forbids storing raw tokens. A random token cannot be re-derived for resend.
- Options: (a) store raw token alongside hash — rejected: violates hashed-at-rest spirit, DB leak exposes live locators; (b) new random token per resend — rejected: changes `inviteLink`, breaks already-emailed links, violates FR-CAR-015 "same inviteLink"; (c) deterministic token = `base64url(HMAC-SHA256(inviteId, INVITE_TOKEN_SECRET))` — chosen: recomputable on resend, unguessable without secret, hash stored for lookup.
- Decision: derived token; `token_hash = SHA-256(raw)` stored; raw exists only inside `inviteLink`.
- Rationale: satisfies all three constraints simultaneously; secret held in SSM/`.env` like other signing keys; entropy bound by UUID uniqueness + secret.
- Consequences: `core-tokens` units; `INVITE_TOKEN_SECRET` env; token rotation = secret rotation (invalidates all pending invites — acceptable, invites are short-lived).
- Inherited: partial — storage class `inherited:HLD-MEDO-CARE-001@1.0#HD-CARE-02`.
- Links: HD-CARE-02, FR-CAR-005/014/015, §4.7, §8.1/8.5

### LD-CARE-03: Invite email normalization + resend timestamp storage

- Status: accepted
- Context: HD-CARE-03 requires stored resend timestamps; email compare must be deterministic.
- Options: (a) separate `invite_resends` table — rejected: one row per resend for ≤3 meaningful entries is waste; (b) `resend_timestamps timestamptz[]` column — chosen.
- Decision: PG array column; cap = count of entries within trailing 24 h at request time; `caregiver_email` stored lowercase with CHECK.
- Rationale: exact rolling-window semantics, zero extra tables, trivial Drizzle mapping.
- Consequences: §5.1 columns; `appendResendTimestamp` repo unit.
- Inherited: partial — bookkeeping shape `inherited:HLD…#HD-CARE-03`.
- Links: HD-CARE-03, FR-CAR-015, §5.1

### LD-CARE-04: Atomic transition guards

- Status: accepted
- Context: single-use tokens + exactly-once expiry + terminal-state absorbing need race-safe transitions.
- Options: (a) `SELECT … FOR UPDATE` then UPDATE — rejected: longer lock hold, more code; (b) conditional `UPDATE … WHERE status=<expected>` — chosen: single statement, row-lock atomic, loser sees 0 rows.
- Decision: all invite/link transitions via guarded UPDATEs (§8); conflict mapping: 0-row on token routes → uniform 404; on id routes → 404/409 per route.
- Rationale: simplest correct concurrency at <50-user scale; no deadlocks (single-row writes).
- Consequences: `transitionInvite` repository signature carries `from` status; §9 idempotency table.
- Inherited: no
- Links: FR-CAR-014/018/022, §8.3/8.6, §9

### LD-CARE-05: `inviteLink` construction

- Status: accepted
- Context: `CareLinkInviteCreated.inviteLink` must be a usable URL; base domain locked (`app.simmaps.com`) but landing path is frontend-owned (OQ-HLD-CARE-01).
- Options: (a) hardcode path — rejected: frontend route not yet fixed; (b) env-configurable base+path — chosen.
- Decision: `INVITE_LINK_BASE` env (default `https://app.simmaps.com/invite/`) + raw token appended; frontend LLD owns the `/invite/{token}` page and MUST match this base or the env is updated at deploy.
- Rationale: keeps Care independent of frontend routing; env change = config not code.
- Consequences: §13 env; OQ-LLD-CARE-02 tracks frontend path confirmation (non-blocking).
- Inherited: partial — base domain `inherited:.scratch/medo-hld/issues/01-domain-selection.md@2026-11-22`.
- Links: OQ-HLD-CARE-01, OQ-CAR-01, FR-CAR-003

### LD-CARE-06: Directory cache mechanics + invalidation scope

- Status: accepted
- Context: ticket-09 mandates 60 s caller-side cache + event invalidation; catalog grants Care only `AccountDeleted` consumption.
- Options: (a) subscribe `ProfileChanged` too — rejected here: catalog amendment needed upstream; benefit marginal (email immutable → only displayName freshness); (b) in-process Map, 60 s TTL, invalidate on `AccountDeleted` only — chosen.
- Decision: `directoryCache` Map `{dto, expiresAt}`; `get` serves within TTL else miss→live call; `invalidate(userId)` bound to `AccountDeleted` consumer; NO stale-serve on error.
- Rationale: HD-CARE-06 already accepts ≤60 s staleness; email-match correctness unaffected (email immutable per Identity LD-ID-15); HLD §6.3's ProfileChanged claim flagged OQ-LLD-CARE-01 for upstream wording, non-blocking.
- Consequences: §4.12, §8.9, §11; single-instance assumption holds (`inherited:ticket-02/09`).
- Inherited: partial — TTL+invalidation obligation `inherited:…/09-rate-limiting-caching.md@2026-11-21`.
- Links: HD-CARE-06, ticket-09, OQ-LLD-CARE-01

### LD-CARE-07: Error envelope + code registry

- Status: accepted
- Context: sibling LLD fixed `{error:{code,message,requestId}}` (LD-ID-12); consistency required (§6.3).
- Options: (a) invent Care-specific envelope — rejected: forks platform convention; (b) adopt sibling envelope — chosen.
- Decision: identical envelope; registry = 8 codes §14; dead-token uniformity maps all dead classes → `NOT_FOUND`.
- Rationale: sibling consistency; `OQ-LLD-SYS-01` already tracks platform-wide adoption.
- Consequences: §6/§14.
- Inherited: yes:LLD-MEDO-IDENTITY-001@0.1-draft#LD-ID-12
- Links: OQ-LLD-SYS-01, FR-CAR-007

### LD-CARE-08: `AccountDeleted` reaction tx + purge order

- Status: accepted
- Context: HD-CARE-04 fixed single-tx reaction + `endedBy`=deleted userId; purge ordering vs outbox insert needs pinning.
- Options: (a) mark-ended then keep rows — rejected: violates NFR-CAR-05 purge obligation; (b) outbox inserts → row deletes in one tx — chosen.
- Decision: tx order = find active links → outbox `CareLinkEnded` per link → cancel pending invites → DELETE all link+invite rows involving user → commit.
- Rationale: events carry full payload so row deletion loses nothing consumers need; atomicity prevents partial purge.
- Consequences: §8.7, §9 row; surviving party's check-link denies immediately (rows gone).
- Inherited: partial — reaction `inherited:HLD-MEDO-CARE-001@1.0#HD-CARE-04`.
- Links: HD-CARE-04, FR-CAR-026/027, NFR-CAR-05

### LD-CARE-09: `caregiver_email` snapshot on `care_links`

- Status: accepted
- Context: FR-CAR-002b requires create-time conflict when an active link exists for patient+invite-email; links store only `caregiverId`; no email→userId directory lookup exists (`GET /v1/users/{id}` is by id only).
- Options: (a) directory fan-out over patient's links at create — rejected: N calls, makes create directory-dependent contradicting HD-CARE-06 classification; (b) denormalized `caregiver_email` snapshot written at accept (email already fetched for match) — chosen: single indexed query, email immutable upstream so never stale.
- Decision: `care_links.caregiver_email` column (§5.2); `findActiveByEmail` serves FR-CAR-002b; accept-time pair-unique index is backstop for edge cases.
- Rationale: zero extra calls, deterministic, PII already stored on invites; immutability makes snapshot exact.
- Consequences: §5.2 column+index; `createInvite` guard; `createLinkForAccept` writes snapshot.
- Inherited: no
- Links: FR-CAR-002, HD-CARE-05, LD-ID-15 (email immutability)

### LD-CARE-10: `check-link` / `patients/{id}/links` response minimalism

- Status: accepted
- Context: catalog fixes purpose not payload shape; consumers need only active status / id pairs.
- Options: (a) rich DTOs with displayName/role — rejected: leaks directory data to internal callers, wider contract; (b) minimal `{active}` / `{linkId,caregiverId}[]` — chosen per catalog "minimal payloads" convention.
- Decision: `check-link` → `{active: boolean}`; `patients/{id}/links` → `{links:[{linkId,caregiverId}]}`.
- Rationale: catalog conventions (minimal-change payloads, DTO rule); consumers resolve names via own directory caches if needed.
- Consequences: §6 internal rows; contract tests pin shape.
- Inherited: partial — catalog conventions `service-catalog.md#conventions@2026-11-22`.
- Links: FR-CAR-023/024, catalog §Care internal REST

### LD-CARE-11: Env validation unit

- Status: accepted
- Context: §13 requires named fail-fast env unit.
- Options: (a) ad-hoc `process.env` reads — rejected: silent missing-config failures; (b) `bootstrap/loadConfig` zod-validated — chosen (sibling pattern).
- Decision: `loadConfig()` parses+validates all §13 vars at boot; missing required → throw, no listen.
- Rationale: identical to Identity LD-ID-16; deterministic boot.
- Consequences: bootstrap step 0; §13 table is the schema source.
- Inherited: no (sibling-consistent)
- Links: §13, LD-ID-16

## 17. Traceability matrix

| Upstream element | LLD element | Verification surface |
|---|---|---|
| HLD `webapi-public` block | §3 `webapi-public-routes`/`webapi-authn`/`webapi-rate-limit`; §4.1/4.3/4.4 | contract tests all public routes |
| HLD `webapi-internal` block | §3 `webapi-internal-routes`; §4.2; §11 inbound spec | contract tests service-JWT matrix |
| HLD `invite-core` block | §3 `core-invite`/`core-tokens`; §4.5/4.7; §5.1; §6 invite routes; §8.1–8.5 | unit+integration invite suite |
| HLD `link-core` block | §3 `core-link`; §4.6; §5.2; §6 link/check/inventory routes; §8.6 | integration link suite |
| HLD `directory-client` block | §3 `infra-identity-client`; §4.12; §8.9; §11 outbound | integration cache/client tests |
| HLD `account-deletion-consumer` block | §3 `app-account-deletion-consumer`; §4.8; §8.7; §9 row | integration deletion suite |
| HLD `invite-expiry-sweep` block | §3 `app-invite-expiry-sweep`; §4.9; §8.3/8.8; §10 | integration sweep tests |
| HLD `persistence` block | §3 `infra-persistence`; §4.10; §5 all tables | repo integration tests |
| HLD `eventing` block | §3 `infra-eventing`; §4.11; §7; §10 workers | eventing integration tests |
| HLD `rate-limit` block | §3 `webapi-rate-limit`; §4.4; §12 class table | contract 429 tests |
| HD-CARE-01 block decomposition | §3 module map (10 blocks → 12 modules) | — |
| HD-CARE-02 token storage | LD-CARE-02; §4.7; §5.1 `token_hash` | unit token tests |
| HD-CARE-03 resend cap | LD-CARE-03; §5.1 `resend_timestamps`; §8.5 | integration cap tests |
| HD-CARE-04 AccountDeleted tx | LD-CARE-08; §8.7; §9 row | integration cascade tests |
| HD-CARE-05 authz ordering | §8.4 pre-tx directory reads; §9 | integration accept/decline |
| HD-CARE-06 directory failure policy | §6 per-route bindings; §14.1 rows; §8.2/8.9 | failure-mode tests |
| 8 public contract rows | §6 invite/link/list/platform subsections | contract tests |
| 2 internal contract rows | §6 check-link/patients-links; §11 inbound | contract tests |
| 5 published events | §7 payload tables; §9 outbox rows | contract event tests |
| `AccountDeleted` consumed | §7 consumed table; §4.8; §10 consumer | integration consumer tests |
| `invite-expiry-sweep` job | §10 job table; §4.9; §8.8 | sweep integration tests |
| FR-CAR-001…028 groups | §6 routes + §8 algorithms + §5 schema | per §15 mapping |
| NFR-CAR-01…06 | §12 observability; §13 config; §14 failures | metric/smoke checks |

## 18. Glossary, assumptions, risks and open questions

### 18.1 Glossary deltas

Terms used → `GLOSSARY.md`: Patient, Caregiver, Care Link, Care Link Invite. PRD-flagged `proposed-glossary-entry` terms carried: **check-link**, **Invite token**, **Fresh cycle**, **Invite attempt**. No new LLD terms. Avoid-list clean: no friend/request/connection; "account" only for Identity aggregate; no alarm/alert.

### 18.2 Assumptions

| Assumption | Owner | Revisit trigger |
|---|---|---|
| `@kiro-ai-bit/eventing` exports `ensureSchema`/`createPublisherWorker`/`createConsumerWorker` with cited signatures | implementer | first integration run vs `medo-shared` package |
| `@kiro-ai-bit/contracts` accepts new Care DTO schemas without schema change | implementer | contracts package authoring in this ticket |
| Identity email immutable (LD-ID-15) keeps `caregiver_email` snapshots exact | reviewer | Identity profile-mutable-fields change |
| Single instance per service holds | user/ops | horizontal scaling (cache/limit stores swappable) |
| `INVITE_LINK_BASE` path `/invite/` matches frontend route | frontend LLD | Frontend LLD authoring (OQ-LLD-CARE-02) |
| JWKS cache 300 s acceptable vs 25-min token TTL | reviewer | Identity key-rotation incident |

### 18.3 Risks

| Risk | Mitigation |
|---|---|
| `INVITE_TOKEN_SECRET` rotation invalidates all pending invites | accepted — invites are 7-day locators; rotation is rare ops event; document in runbook |
| HMAC-derived token reduces entropy vs random | UUID uniqueness + secret secrecy; hash lookup unchanged; revisit if threat model changes (LD-CARE-02 supersession path) |
| Directory fan-out on `GET /v1/care/links` for users with many links | bounded by <50-user envelope + 60 s cache; NFR-CAR-03 |
| `caregiver_email` snapshot stale if Identity ever allows email change | guarded by assumption §18.2 + accept-time pair-unique backstop |
| Single-instance in-memory directory cache/rate-limit lost on restart | self-heals ≤TTL; documented exception `inherited:ticket-09` |
| Care outage = platform-wide authz deny | fail-closed by design; ~99% target; consumer 15 s positive cache absorbs blips (HLD §18.3) |

### 18.4 Open questions

- OQ-LLD-CARE-01: HLD §6.3 promises directory-cache invalidation on `ProfileChanged`, but catalog grants Care only `AccountDeleted` consumption. LLD binds invalidation to `AccountDeleted` + 60 s TTL (LD-CARE-06) — correct because email is immutable; only displayName freshness is TTL-bounded (accepted HD-CARE-06 window). Upstream wording amendment optional. Owner: user; blocks-tasks: **no**.
- OQ-LLD-CARE-02: `INVITE_LINK_BASE` landing path (`/invite/{token}`) must match the frontend invite page — owner: frontend LLD (carries OQ-HLD-CARE-01); blocks-tasks: **no** (env-configurable).
- OQ-CAR-01/03/04 carried: resolved upstream (domain ticket / HD-CARE-04 / retention confirmed) — see HLD §18.4.

### 18.5 TBD register

None — zero `TBD-lld:` items.

## Appendix A. Task-readiness checklist result

- Result: **pass**
- Date: 24-11-26 14-50-52 UTC
- Checker: Devin (self-check vs `lld-standard.md` §7 + `lld.schema.json` via `shared/scripts/validate_lld.py`)
- Conditions: none — all §7 items verified: header complete; upstream HLD/PRD approved; zero open `blocks-tasks`; all LD-CARE records `accepted`; 10/10 HLD blocks → modules → units; 10/10 contract rows realized + platform surface; 5 published + 1 consumed event with payload tables; `care_db` 3 owned tables + outbox participation + offsets fully specified; every write path has tx row; job diff vs `scheduled-jobs.md` = 1 owned, zero invented; every retryable command has concrete idempotency; §17 covers all HLD elements + FR/NFR groups; zero code bodies; all FIGs referenced.

## Appendix B. Revision history

None — initial version


