---
prd_id: PRD-MEDO-CARE-001
title: Care Service — Care Links and invite lifecycle
application: Medo
component: Care
profile: backend-microservice
version: "1.0"
status: approved
author: Devin
approver: Sir Asim
approval_date: 22-11-26 02-40-44 UTC
upstream:
  feature_list: docs/features/feature-list.md@2026-11-20
  service_catalog: docs/contracts/service-catalog.md@2026-11-22
  glossary: GLOSSARY.md@2026-11-21
  architecture_standard: docs/architecture/MicroservicesApps-Architecture-Standard.md
downstream: [HLD, LLD, tasks]
hld_readiness: pass
supersedes: none
superseded_by: null
---

# PRD-MEDO-CARE-001: Care Service — Care Links and invite lifecycle

## 1. Problem statement

Medo's core trust relationship is the **Care Link**: a patient-initiated, email-invited bond that lets a **Caregiver** manage medicines and doses for a **Patient**. Every patient-scoped authorization decision in the platform (medicine edits, dose marking, schedule changes, gamification reads, reminder fan-out) resolves through Care's `check-link` answer, and every account-deletion safety rule depends on Care's link inventory.

Current state: none — greenfield build; there is no workaround in production. The cost of getting this wrong is total: if link state is duplicated or cached wrongly, a revoked caregiver retains access (privacy breach) or a legitimate one is denied (feature dead); if invites misbehave, the onboarding funnel — the only path by which caregivers ever join — breaks silently.

Quantification: not applicable at hackathon scale — load envelope is <50 concurrent users (`platform-quality-baseline.md`). The binding constraint is correctness of invite/link state transitions and instant-revocation semantics, not throughput.

Trace: `docs/features/feature-list.md` §§1, 3, 7 (roles, authorization, invite & management), Map 1 tickets 01/03/07, Map 2 ticket 02, Map 3 tickets 05–06/09–10.

## 2. Goals and non-goals

### 2.1 Goals

- G-1: A Patient can invite a Caregiver by email; the invite is single-use, expires after 7 days, and allows at most 3 resends per rolling 24 h per attempt. [§1]
- G-2: A Caregiver can accept or decline an invite addressed to their email; acceptance creates an active Care Link. [§1]
- G-3: Either party can end an active Care Link at any time; revocation is instant for all consumers. [§1]
- G-4: Every Medo service can answer "is this caregiver currently linked to this patient" synchronously, without storing link state. [§1]
- G-5: Account deletion is safe in both directions: Patients are refused deletion while links are active (Identity enforces via Care's active-links API), and `AccountDeleted` ends every link involving the deleted user. [§1]
- G-6: Invite expiry is enforced even between hourly sweeps, and expired invites notify the patient exactly once. [§1]

### 2.2 Non-goals

- NG-1: Sending the invite email itself — Care only publishes `CareLinkInviteCreated`; Notification Service owns all delivery (`service-catalog.md`, Map 2 ticket 05).
- NG-2: User accounts, profiles, credentials, sessions — owned by Identity Service (Map 2 ticket 01).
- NG-3: Medicines, schedules, doses, points, theme — owned by their respective services (Map 2 tickets 03–06).
- NG-4: Per-link permission granularity — caregiver power is all-or-nothing parity per Map 1 ticket 03; no scoped permissions exist.
- NG-5: A "reason" field or message on unlink — explicitly rejected (Map 1 ticket 07).
- NG-6: Re-linking without a fresh invite — ended links require a new invite cycle (Map 1 ticket 07).
- NG-7: Link-state storage in other services — only consumer-side positive check-link caching (~15 s) is permitted (Map 2 ticket 02, Map 3 ticket 09).
- NG-8: Caregiver-side reminder scheduling — reminders are Notification's concern fed by link state, not a Care capability.
- NG-9: HLD/LLD/implementation — downstream artifacts per Architecture Standard.

## 3. Users, actors, and roles

| Actor | Role (glossary term) | Acts on behalf of | Authz requirement summary |
|---|---|---|---|
| Patient | Patient | self | Creates/cancels/resends own pending invites; lists own links; ends links they are party to; cannot accept/decline invites (wrong role) |
| Caregiver | Caregiver | self (account powers only) | Accepts/declines invites addressed to their account email; lists own links; ends links they are party to; zero patient-account powers (cannot create invites for a patient) |
| Anonymous visitor | none (invite token holder) | self | May preview an invite via `GET /v1/care/invites/{token}` within rate limits; token is a locator, never authorization |
| Medo service | internal service caller | the service's own operations | May call `check-link` and `patients/{id}/links` with a valid internal service token; never with a user token |
| Notification service | event consumer | Medo platform | Consumes all 5 Care events for email + feed + recipient mapping; not a REST caller |
| Identity service | upstream provider + event publisher | Medo platform | Provides `GET /v1/users/{id}` directory lookups (displayName, email); publishes `AccountDeleted` which Care consumes |
| System/job | embedded `invite-expiry-sweep` job | Care itself | Marks expired invites and emits `CareLinkInviteExpired` once per invite, hourly at `:07` |

## 4. User stories / capability inventory

Service-scoped stories (backend profile §4):

- US-CAR-01: As a Patient, I want to invite a caregiver by email so that they can start managing my medicines. [FR-CAR-001…004]
- US-CAR-02: As a caregiver invitee, I want to preview an invite link and see who invited me before deciding, without needing an account. [FR-CAR-006…008]
- US-CAR-03: As a Caregiver, I want to accept an invite addressed to me so that a Care Link activates. [FR-CAR-009…012]
- US-CAR-04: As a Caregiver, I want to decline an invite so that the patient sees the decline and can re-invite later. [FR-CAR-013]
- US-CAR-05: As a Patient, I want to resend or cancel a pending invite so that I control the invite lifecycle. [FR-CAR-014…016]
- US-CAR-06: As either party, I want to end a Care Link instantly so that the other side loses access immediately. [FR-CAR-020…022]
- US-CAR-07: As a Medo service, I want synchronous authorization and active-links answers so that I never store link state. [FR-CAR-023…025]
- US-CAR-08: As the platform, I want link lifecycle events so that Notification can message the right people and consumers can invalidate caches. [FR-CAR-005, 009, 011, 013, 017, 019, 022, 027]
- US-CAR-09: As the platform, I want expired invites to close themselves so that stale invites cannot be accepted. [FR-CAR-004, 018, 019]
- US-CAR-10: As the platform, I want account deletion to close all of a user's links and invites so that no orphaned access remains. [FR-CAR-026, 027]

## 5. Functional requirements

### 5.1 Invite creation & preview

- FR-CAR-001: WHEN `POST /v1/care/links/invites` is called with a valid `{caregiverEmail}` under a Patient session, the Care service SHALL create a Care Link Invite bound to that patient and email, with a single-use token, 7-day expiry, and a resend cap of 3 per rolling 24 h. [US-CAR-01]
  - AC-CAR-001a: created invite is pending with `expiresAt = createdAt + 7d` and a fresh resend counter — verification: integration test.
- FR-CAR-002: IF `POST /v1/care/links/invites` targets an email that already has a pending invite from the same patient, or an active Care Link already exists between that patient and a caregiver account with that email, THEN the Care service SHALL reject with a conflict response. [US-CAR-01]
  - AC-CAR-002a: duplicate pending invite → conflict, no second invite — verification: integration test.
  - AC-CAR-002b: (negative) invite to an email already actively linked → conflict — verification: integration test.
- FR-CAR-003: WHEN an invite is created, the Care service SHALL publish `CareLinkInviteCreated` with payload `{inviteId, patientId, caregiverEmail, inviteLink, expiresAt}` in the `{eventId, occurredAt}` envelope. [US-CAR-08]
  - AC-CAR-003a: exactly one event per invite creation; `inviteLink` carries the single-use token — verification: contract test.
- FR-CAR-004: The Care service SHALL treat an invite as expired at request time whenever `now > expiresAt`, regardless of whether the hourly sweep has run. [US-CAR-09]
  - AC-CAR-004a: accept/decline/resend/preview on a past-expiry invite is rejected even before the sweep marks it — verification: integration test with mocked clock.
- FR-CAR-005: The Care service SHALL store invite tokens only as hashes; the raw token SHALL appear only inside `inviteLink` delivered via the invite email. [US-CAR-01, US-CAR-10]
  - AC-CAR-005a: persisted invite row contains no usable raw token — verification: unit test on persistence layer.
- FR-CAR-006: WHEN `GET /v1/care/invites/{token}` is called with a valid, unexpired, unused invite token, the Care service SHALL return a preview containing the inviting patient's displayName and the invite expiry, resolved via the Identity directory. [US-CAR-02]
  - AC-CAR-006a: preview returns patient displayName + expiresAt and no other user fields — verification: contract test.
- FR-CAR-007: IF `GET /v1/care/invites/{token}` receives an unknown, expired, accepted, declined, cancelled, or malformed token, THEN the Care service SHALL return a not-found-class response without revealing which state applied. [US-CAR-02]
  - AC-CAR-007a: (negative) all dead-token classes return the same response shape — verification: contract test.
- FR-CAR-008: The Care service SHALL NOT require a session for invite preview; the token is a locator only and confers no accept/decline authority. [US-CAR-02]
  - AC-CAR-008a: preview works unauthenticated within public rate limits — verification: contract test.

### 5.2 Accept & decline

- FR-CAR-009: WHEN `POST /v1/care/invites/{token}/accept` is called with a valid Caregiver session whose account email matches the invite's `caregiverEmail`, and the invite is pending and unexpired, the Care service SHALL mark the invite accepted, create an active Care Link `{patientId, caregiverId}`, and publish `CareLinkCreated` with `{linkId, patientId, caregiverId}`. [US-CAR-03]
  - AC-CAR-009a: after accept, `check-link` returns active for the pair — verification: integration test.
  - AC-CAR-009b: exactly one `CareLinkCreated` per link — verification: contract test.
- FR-CAR-010: IF `POST /v1/care/invites/{token}/accept` is called with a Patient-role session, a session whose account email does not match `caregiverEmail`, or an invalid/expired/used token, THEN the Care service SHALL reject and SHALL create no link and emit no event. [US-CAR-03]
  - AC-CAR-010a: (negative) each rejected class leaves invite and link state unchanged — verification: integration test.
- FR-CAR-011: The Care service SHALL verify the accepting/declining account's email via the Identity directory `GET /v1/users/{id}` at request time (caller-side cached per Map 3 ticket 09), never trusting client-supplied email. [US-CAR-03, US-CAR-04]
  - AC-CAR-011a: mismatched-email accept is rejected even with a valid Caregiver session — verification: integration test (Identity stubbed).
- FR-CAR-012: IF an accept targets an invite whose patient account no longer exists (patient deleted after invite creation), THEN the Care service SHALL reject and SHALL NOT create a link. [US-CAR-10]
  - AC-CAR-012a: orphaned-invite accept fails cleanly — verification: integration test.
- FR-CAR-013: WHEN `POST /v1/care/invites/{token}/decline` is called under the same authz rules as accept, the Care service SHALL mark the invite declined and publish `CareLinkInviteDeclined` with `{inviteId, patientId, caregiverId}`; the decline SHALL be silent to the caregiver beyond confirmation and visible to the patient only as invite status. [US-CAR-04]
  - AC-CAR-013a: declined invite cannot be accepted later; patient sees declined status — verification: integration test.
- FR-CAR-014: Invite tokens are single-use: once an invite reaches accepted, declined, expired, or cancelled state, its token SHALL be permanently dead. [US-CAR-01, US-CAR-09]
  - AC-CAR-014a: replaying a consumed token on accept/decline/preview is rejected — verification: integration test.

### 5.3 Resend, cancel & re-invite cycles

- FR-CAR-015: WHEN `POST /v1/care/invites/{id}/resend` is called by the inviting patient on a pending, unexpired invite, the Care service SHALL re-publish `CareLinkInviteCreated` for the same invite (same `inviteId` and `inviteLink`), counting the resend against the 3-per-rolling-24h cap. [US-CAR-05]
  - AC-CAR-015a: resend does not extend `expiresAt` and does not reset the invite — verification: integration test.
  - AC-CAR-015b: a 4th resend inside the rolling 24 h window is rejected — verification: integration test.
- FR-CAR-016: WHEN `POST /v1/care/invites/{id}/cancel` is called by the inviting patient on a pending invite, the Care service SHALL mark it cancelled, kill its token, and SHALL emit no event (cancel is silent per Map 1 ticket 07). [US-CAR-05]
  - AC-CAR-016a: cancelled invite cannot be accepted/resend; no Care event is published — verification: integration test.
- FR-CAR-017: IF `POST /v1/care/invites/{id}/resend` or `/cancel` is called by anyone other than the inviting patient, or on a non-pending invite, THEN the Care service SHALL reject. [US-CAR-05]
  - AC-CAR-017a: (negative) caregiver session and stranger sessions cannot resend/cancel — verification: contract test.
- FR-CAR-018: WHEN an invite expires — via request-time check (FR-CAR-004) or the hourly sweep — the Care service SHALL transition it to expired and publish `CareLinkInviteExpired` with `{inviteId, patientId}` exactly once. [US-CAR-09]
  - AC-CAR-018a: repeated expiry evaluation emits no duplicate event (status transition is the guard) — verification: integration test.
- FR-CAR-019: The `invite-expiry-sweep` job SHALL run hourly at `:07`, scan pending invites with `expiresAt <= now`, and apply FR-CAR-018 transitions; job failure SHALL follow the stateless-tick pattern (log + Sentry + next tick retries). [US-CAR-09]
  - AC-CAR-019a: an invite expired up to 60 min ago is marked and emitted by the next sweep — verification: integration test.
- FR-CAR-020: After an invite reaches declined, expired, or cancelled state, a new `POST /v1/care/links/invites` for the same patient+email SHALL create a fresh invite with a new 7-day window and fresh resend cap (fresh-cycle rule). [US-CAR-05]
  - AC-CAR-020a: post-decline re-invite succeeds with reset counters — verification: integration test.

### 5.4 Link listing & ending

- FR-CAR-021: WHEN `GET /v1/care/links` is called under any valid session, the Care service SHALL return the caller's active Care Links in both directions (as patient and as caregiver), each with the counterpart's `userId` and `displayName` resolved via the Identity directory. [US-CAR-06]
  - AC-CAR-021a: a user who is patient in one link and caregiver in another sees both, correctly directed — verification: integration test.
  - AC-CAR-021b: (negative) ended links are absent from the response — verification: integration test.
- FR-CAR-022: WHEN `POST /v1/care/links/{id}/end` is called under a session belonging to either party of that link, the Care service SHALL mark the link ended with `endedBy` attribution and publish `CareLinkEnded` with `{linkId, patientId, caregiverId, endedBy}`. [US-CAR-06, US-CAR-08]
  - AC-CAR-022a: after end, `check-link` returns inactive immediately — verification: integration test.
  - AC-CAR-022b: (negative) a session belonging to neither party is rejected — verification: contract test.
  - AC-CAR-022c: ending an already-ended or unknown link is rejected with no duplicate event — verification: integration test.
- FR-CAR-023: WHILE a Care Link is active, the Care service SHALL answer `GET /v1/care/check-link?patientId=&caregiverId=` with active status; once ended, it SHALL answer inactive on the very next call — Care performs no caching of its own answers. [US-CAR-07]
  - AC-CAR-023a: end → immediate inactive on next check-link call — verification: integration test.
- FR-CAR-024: The Care service SHALL answer `GET /v1/care/patients/{id}/links` with the patient's active links (linkId + caregiverId per link) for the Identity deletion check and Notification recipient mapping. [US-CAR-07]
  - AC-CAR-024a: response contains only active links — verification: contract test.
- FR-CAR-025: IF `check-link` or `patients/{id}/links` is called with a user token, an expired token, or no token, THEN the Care service SHALL reject; these routes accept Medo service tokens only. [US-CAR-07]
  - AC-CAR-025a: (negative) user JWT and anonymous calls get 401/403 — verification: contract test.

### 5.5 Events, deletion & invite visibility

- FR-CAR-026: WHEN Care consumes `AccountDeleted` for a user, the Care service SHALL end every Care Link involving that user (as patient or as caregiver) and cancel every pending invite where that user is the patient, publishing `CareLinkEnded` per ended link. [US-CAR-10]
  - AC-CAR-026a: after processing, `check-link` returns inactive for all the user's pairs and no pending invite of theirs remains acceptable — verification: integration test.
- FR-CAR-027: The Care service SHALL publish `CareLinkEnded` for links closed by `AccountDeleted` so the surviving party receives feed/banner notification; `endedBy` SHALL identify the deleted account. [US-CAR-08, US-CAR-10]
  - AC-CAR-027a: each link ended via `AccountDeleted` emits exactly one `CareLinkEnded` — verification: contract test.
- FR-CAR-028: WHEN `GET /v1/care/invites` is called under a session, the Care service SHALL return the caller's pending invites: for a Patient, invites they created; for a Caregiver, invites addressed to their account email. [US-CAR-05]
  - AC-CAR-028a: patient sees own pending invites with status; caregiver sees invites awaiting their action — verification: contract test.

## 6. Non-functional requirements

| NFR-ID | Category | Metric + threshold + condition | Source/justification |
|---|---|---|---|
| NFR-CAR-01 | performance/latency | Public reads (`GET /v1/care/invites/{token}`, `GET /v1/care/links`) p95 < 300 ms; public writes (invite create/resend/cancel, accept/decline, link end) p95 < 500 ms; internal `check-link` + `patients/{id}/links` p95 < 200 ms | `platform-quality-baseline.md` route classes |
| NFR-CAR-02 | availability/reliability | ~99% during hackathon period; dependency failure returns clean 4xx/5xx JSON, never crash/hang; own-DB failure → 503 | `platform-quality-baseline.md` |
| NFR-CAR-03 | scalability | < 50 concurrent users; check-link volume is bounded by consumer-side 15 s positive caching (Map 3 ticket 09); invite traffic is minimal | `platform-quality-baseline.md` load envelope |
| NFR-CAR-04 | security/authz | Invite tokens single-use, 7-day TTL, stored hashed; token = locator only — accept/decline require session + email match; internal routes accept Medo service tokens only; per-route rate limits per Map 3 ticket 09 (public 30/min/IP, auth'd writes 60/min/userId, reads 300/min/user) | Map 1 tickets 03/07, Map 2 ticket 07, Map 3 ticket 09 |
| NFR-CAR-05 | data/privacy | `caregiverEmail` + counterpart displayNames are PII resolved via Identity directory; invite/link rows purged for a user on `AccountDeleted`; no backups in v1 (accepted risk) | `platform-quality-baseline.md` retention table |
| NFR-CAR-06 | observability | Pino JSON logs + `X-Request-Id`/`eventId` correlation; `GET /metrics` RED + custom counters (invites created/accepted/declined/expired/cancelled, links created/ended, check-link calls, sweep runs); Sentry project `medo-care`; `/health` public, `/ready` checks own DB + `broker_db` | `platform-observability.md` + PRD deltas |

† Offline/resilience and accessibility NFR categories are frontend-profile only — not applicable to this backend PRD.

### 6.1 Scaling & operational needs

- Load profile: `check-link` is the highest-volume Care route — every patient-scoped call across all services passes through it, dampened by consumer-side 15 s positive caching (Map 3 ticket 09). Invite and link-management traffic is minimal. All volumes sit far below the platform envelope.
- Scheduled jobs: `invite-expiry-sweep` hourly at `:07` — the only Care job (`scheduled-jobs.md`; no deltas). Expiry is also enforced at request time (FR-CAR-004), so the job is a backstop emitter, not the enforcement point.
- Statefulness: link + invite rows and the outbox live in own `care_db`; rate-limit counters are in-memory per Map 3 ticket 09; no in-process link cache (FR-CAR-023).
- Health: `GET /health` public liveness; `GET /ready` internal readiness checking own Postgres DB + `broker_db` reachability (publisher + `AccountDeleted` consumer dependency).
- Deployment independence: independently containerized per Architecture Standard; runtime couplings are the Identity directory lookup and `broker_db` event transport — both declared in §10/§11.

## 7. Scope boundaries

### 7.1 In scope

- Care Link Invite lifecycle: create, preview, accept, decline, resend, cancel, expiry, fresh-cycle re-invite.
- Care Link lifecycle: list (both directions), end by either party, instant-revoke semantics.
- Internal authorization APIs: `check-link`, `patients/{id}/links`.
- Five published events + `AccountDeleted` consumption (link ending + invite cancellation + per-link `CareLinkEnded`).
- Invite-expiry sweep job; request-time expiry enforcement.
- Email-match authorization on accept/decline via Identity directory.

### 7.2 Out of scope

- Invite email delivery, auth emails, feed rows, push — Notification Service (`service-catalog.md`).
- User identity, email verification state, sessions — Identity Service.
- Dose outcomes, medicine data, schedules — Schedule & Dose / Medicine Services.
- Harmony Points / theme — Gamification Service.
- Per-link permissions, unlink reasons, link notes/messages — rejected in Map 1 (see §2.2).
- Link-state caching inside Care — none exists by design (FR-CAR-023); consumer caching is their contract.
- HLD/LLD/implementation → downstream artifacts per Architecture Standard.

### 7.3 Dependencies on locked decisions

- `docs/features/feature-list.md` §§1, 3, 7 — roles, caregiver parity + either-side unlink, invite rules.
- `docs/contracts/service-catalog.md` — Care REST surface (8 public + 2 internal), 5 events, `AccountDeleted` consumption.
- `docs/contracts/frontend-map.md` — Care Links management row; Care Links are API-only in Dexie (never offline-cached).
- `docs/architecture/platform-quality-baseline.md` — latency/availability/retention/resilience defaults.
- `docs/architecture/platform-observability.md` — logging/metrics/health/Sentry defaults.
- `docs/architecture/scheduled-jobs.md` — `invite-expiry-sweep` cadence.
- `GLOSSARY.md` — Patient, Caregiver, Care Link, Care Link Invite.
- Map 3 tickets 05–06/09–10 (via `.scratch/medo-backend/`) — gateway pass-through, internal service-JWT authn (`aud=medo-care`), rate limits, directory/check-link cache-invalidation events.

### 7.4 Open questions

- OQ-CAR-01: `inviteLink` base URL (`app.<domain>`) — pending Map 4 fog domain selection; owner: user; blocks-HLD: no (HLD treats as env config).
- OQ-CAR-02: ~~contract-gap — pending-invite listing route~~ — RESOLVED 2026-11-22: `GET /v1/care/invites` added to `service-catalog.md` (user-approved amendment, Option A).
- OQ-CAR-03: Whether `endedBy` on `AccountDeleted`-driven `CareLinkEnded` events should be the deleted `userId` or a system marker — owner: HLD; blocks-HLD: no (payload sketch permits either).
- OQ-CAR-04: Invite/link row retention for ended-but-alive parties — current assumption: retained until either party's `AccountDeleted`, no timed purge in v1; owner: user; blocks-HLD: no.

### 7.5 Service boundary statement

The Care Service solely owns the Care Link aggregate and the Care Link Invite lifecycle: invite creation/preview/accept/decline/resend/cancel/expiry, link listing and ending, the synchronous `check-link` authorization answer, the patient active-links inventory, and the five Care events. It does NOT own user accounts or profiles (Identity Service), medicines or the Medicine Catalog (Medicine Service), schedules/doses (Schedule & Dose Service), outbound messaging/feed/push/email delivery (Notification Service), or Harmony Points/theme (Gamification Service). This matches the Care heading in `service-catalog.md`.

## 8. Edge cases and failure modes

| Edge case | Requirement/NFR mapping | Notes |
|---|---|---|
| Accept/decline between expiry and hourly sweep | FR-CAR-004, 018 | Request-time check is enforcement; sweep only emits |
| Double-accept / accept-after-decline / accept-after-cancel | FR-CAR-014 | Single-use token; terminal states are absorbing |
| Invite link forwarded to a different caregiver | FR-CAR-010, 011 | Email match via Identity directory blocks wrong-account accept |
| Patient-role account tries to accept | FR-CAR-010 | Role check on session + email match |
| Duplicate pending invite to same email | FR-CAR-002 | Conflict; resend covers the "send again" need |
| Invite to email already actively linked | FR-CAR-002 | Conflict — re-link requires end + fresh invite |
| Patient deletes account while invites pending | FR-CAR-026 | `AccountDeleted` cancels patient's pending invites |
| Caregiver deletes account with pending invites addressed to their email | FR-CAR-026, §9.4 | Invites cannot be email-matched to userId; they expire naturally or fail at accept (no valid session) — accepted limitation |
| Patient deleted after sending invite, before accept | FR-CAR-012 | Orphaned invite cannot create a link |
| Either party ends link; other party's in-flight dose action | FR-CAR-022, 023 | Next check-link denies; consumer 15 s positive cache is the only grace window (Map 3 ticket 09) |
| `AccountDeleted` for user who is patient in some links, caregiver in others | FR-CAR-026, 027 | All links end regardless of direction; one `CareLinkEnded` each |
| Resend cap boundary (3 vs 4 per 24 h) | FR-CAR-015 | Rolling window; initial send not counted |
| Decline → immediate re-invite | FR-CAR-020 | Fresh cycle: new inviteId, new window, fresh cap |
| Two caregivers linked to same patient | FR-CAR-021 | Many-to-many; each link independent; ending one leaves others |
| Invite token guessing/enumeration | NFR-CAR-04, FR-CAR-007 | Locator-only + single-use + TTL + uniform dead-token response + public rate limit |
| Identity directory unavailable during accept/links/preview | §8.1, §11.1 | Fail closed 503 on cache miss; 60 s caller cache absorbs blips |
| `invite-expiry-sweep` job failure | FR-CAR-019 | Stateless tick: log + Sentry + next tick retries; request-time check still enforces expiry |
| Event publish failure (outbox) | §8.1, platform-quality-baseline | Outbox retries per `@medo/eventing`; no silent loss |

## 9. Data requirements

### 9.1 Owned data

| Entity | Lifecycle | Ownership | Notes |
|---|---|---|---|
| CareLinkInvite (patientId, caregiverEmail, tokenHash, status pending/accepted/declined/expired/cancelled, expiresAt, resend timestamps, createdAt) | create (invite) → terminal state (accept/decline/expire/cancel) → retained | owned solely by Care; never shared | Token stored hashed only (FR-CAR-005) |
| CareLink (patientId, caregiverId, createdAt, endedAt, endedBy) | create (accept) → active → ended (either party or `AccountDeleted`) → retained | owned solely by Care; never shared | Ended links retained for history, invisible to all reads |
| Outbox rows (5 event types) | insert same-tx → publish → delete | owned solely (per-service outbox) | `@medo/eventing` pattern |

### 9.2 Consumed/read data

- User directory `{id, displayName, role, email?}` — provider: Identity Service, contract: `GET /v1/users/{id}` (internal). Used for invite-preview patient displayName, links-list counterpart displayName, and accept/decline email matching (FR-CAR-006, 011, 021). Caller-side cached 60 s per Map 3 ticket 09 with `ProfileChanged`/`AccountDeleted` invalidation.

### 9.3 Shared/community data

None — Care owns no shared entities.

### 9.4 Retention & deletion

- Active links and pending invites: retained for account lifetime.
- Ended links: retained (history) until either party's account is deleted; invisible to all read contracts (FR-CAR-021b).
- Terminal invites (accepted/declined/expired/cancelled): retained until either party's `AccountDeleted`; no timed purge job exists in v1 (`scheduled-jobs.md` — Care has only `invite-expiry-sweep`).
- `AccountDeleted` consumption: ends all links involving the user and cancels all pending invites where the user is the patient (FR-CAR-026); rows involving the deleted user are purged after event publication (NFR-CAR-05).
- Invites merely addressed to a deleted caregiver's email cannot be matched to a userId (invite stores email, not caregiverId, until accept) — they expire naturally or fail at accept; accepted limitation, see §8.
- No backups in v1 — accepted risk (`platform-quality-baseline.md`).

### 9.5 Sensitive data

- `caregiverEmail` on invites = PII; counterpart displayNames resolved transiently via directory.
- Invite tokens = bearer locators: stored SHA-256 hashed, single-use, 7-day TTL; raw value exists only in the emailed `inviteLink`.
- `userId` pairs on links = the authorization substrate; never exposed publicly beyond the caller's own link list.

## 10. External contracts touched

| Contract ID (verbatim) | Direction | Sync/Async | Public/Internal | Authz | Idempotent? | Catalog ref |
|---|---|---|---|---|---|---|
| `POST /v1/care/links/invites` | exposes | REST | public | Patient session | conflict on duplicate pending/active (FR-CAR-002) | catalog §Care public REST |
| `GET /v1/care/invites/{token}` | exposes | REST | public | invite token (locator) + public rate limit | n-a | catalog §Care public REST |
| `POST /v1/care/invites/{token}/accept` | exposes | REST | public | Caregiver session + email match | token single-use | catalog §Care public REST |
| `POST /v1/care/invites/{token}/decline` | exposes | REST | public | Caregiver session + email match | token single-use | catalog §Care public REST |
| `POST /v1/care/invites/{id}/resend` | exposes | REST | public | inviting Patient session | cap-enforced; re-publish same event | catalog §Care public REST |
| `POST /v1/care/invites/{id}/cancel` | exposes | REST | public | inviting Patient session | yes (terminal state absorbing) | catalog §Care public REST |
| `GET /v1/care/invites` | exposes | REST | public | session (caller-scoped pending invites) | n-a | catalog §Care public REST (added 2026-11-22) |
| `GET /v1/care/links` | exposes | REST | public | session (either direction) | n-a | catalog §Care public REST |
| `POST /v1/care/links/{id}/end` | exposes | REST | public | either-party session | yes (repeat → reject, no dup event) | catalog §Care public REST |
| `GET /v1/care/check-link?patientId=&caregiverId=` | exposes | REST | internal | Medo service token (`aud=medo-care`) | n-a | catalog §Care internal REST |
| `GET /v1/care/patients/{id}/links` | exposes | REST | internal | Medo service token (`aud=medo-care`) | n-a | catalog §Care internal REST |
| `GET /v1/users/{id}` | consumes | REST | internal | Medo service token (`aud=medo-identity`) | n-a | catalog §Identity internal REST |
| `CareLinkInviteCreated` | publishes | event | internal | n-a | envelope `{eventId, occurredAt}` | catalog §Event catalog |
| `CareLinkInviteDeclined` | publishes | event | internal | n-a | envelope | catalog §Event catalog |
| `CareLinkInviteExpired` | publishes | event | internal | n-a | envelope; once per invite | catalog §Event catalog |
| `CareLinkCreated` | publishes | event | internal | n-a | envelope | catalog §Event catalog |
| `CareLinkEnded` | publishes | event | internal | n-a | envelope | catalog §Event catalog |
| `AccountDeleted` | consumes | event | internal | n-a | idempotent consumer | catalog §Event catalog |

### 10.1 Exposed contracts — detail

- Invite routes: create/preview/accept/decline/resend/cancel per §5.1–5.3; token-in-path for token-scoped routes, invite-id-in-path for patient-managed routes; all sync REST under `/v1`.
- `GET /v1/care/invites`: pending-invite listing per catalog (added 2026-11-22) — patient sees own created invites, caregiver sees invites addressed to their account email (FR-CAR-028).
- `GET /v1/care/links`: active links both directions with counterpart displayName (directory-resolved).
- `POST /v1/care/links/{id}/end`: either-party end with `endedBy` attribution.
- Internal routes: `check-link` returns active status only; `patients/{id}/links` returns active linkId+caregiverId pairs. Both are read-only, Medo-service-token gated.

### 10.2 Consumed contracts — detail

- `GET /v1/users/{id}` (Identity Service): consumed for (a) invite-preview patient displayName, (b) links-list counterpart displayName, (c) accept/decline email matching — the session `sub` resolves to email via this lookup. Cached 60 s caller-side per Map 3 ticket 09; `ProfileChanged`/`AccountDeleted` events invalidate. Unavailable on cache miss → fail closed 503 (retryable) per §8.1 — displayName/email are required DTO fields and email match is authz, so no fail-open path exists.
- `AccountDeleted` (Identity event): ends all links involving the user + cancels their pending invites; idempotent consumption (repeat delivery finds terminal state, emits nothing new).

### 10.3 Events published & subscribed

- Published: `CareLinkInviteCreated` (invite create + each resend — triggers invite email), `CareLinkInviteDeclined` (decline), `CareLinkInviteExpired` (expiry transition, once per invite), `CareLinkCreated` (accept → link active; accept folded in — always creates link), `CareLinkEnded` (either-party end + every `AccountDeleted`-driven end).
- Payloads carry IDs + changed fields only per catalog conventions; envelope `{eventId, occurredAt}`.
- Subscribed: `AccountDeleted` only — required reaction per FR-CAR-026/027; idempotent consumer (terminal-state guards make redelivery safe).
- Consumers: Notification Service subscribes to all five (invite email + feed rows + recipient mapping); no other service consumes Care events — link state propagates to them via `check-link`/`patients/{id}/links` reads and cache invalidation on `CareLinkEnded` (Map 3 ticket 09).
- Ordering: events are independent; `CareLinkEnded` may arrive before or after consumers' own state changes — consumers must tolerate any order.

### 10.4 Authorization requirements

- Patient session required: `POST /v1/care/links/invites`, `POST /v1/care/invites/{id}/resend`, `POST /v1/care/invites/{id}/cancel` — and only for invites/links where the caller is the patient party.
- Caregiver session + account-email match required: `POST /v1/care/invites/{token}/accept`, `POST /v1/care/invites/{token}/decline` — the invited email is the authorization anchor, not the token.
- Either-party session required: `POST /v1/care/links/{id}/end` — caller must be the patientId or caregiverId of that link.
- Any session: `GET /v1/care/links`, `GET /v1/care/invites` — returns only caller-scoped data.
- Invite token: locator only — preview is the sole token-authorized route; it reveals patient displayName + expiry and nothing actionable.
- Internal routes: Medo service JWT only (`aud=medo-care`); user tokens rejected (FR-CAR-025).
- Patient-scoped resources: Care owns no `/patients/{patientId}/` routes — patientId appears only inside `patients/{id}/links` (internal) and event payloads.
- Acting-identity attribution: `endedBy` on `CareLinkEnded` records which party ended the link; invite accept/decline inherently attribute to the caregiverId.
- Frontend is never trusted: all authz decisions server-side; the frontend merely attaches tokens and displays returned state.

### 10.5 Versioning & compatibility

- All exposed REST contracts under `/v1`; invite tokens and link IDs are opaque strings — format may evolve without contract change.
- Evolution rule: additive-only changes (new optional fields/routes) within `/v1`; breaking changes require a new version prefix and a migration note — per Architecture Standard.
- Known consumers that constrain evolution: Notification (all 5 events — payload field removals would break email/feed composition), Identity (`patients/{id}/links` for deletion check — response shape is load-bearing for the fail-closed delete flow), all services (`check-link` — boolean contract must stay stable), frontend (all public routes).
- Event schema evolution: additive-only unless versioned; payload fields may be added, never removed/renamed without versioning.

## 11. Dependencies and integrations

### 11.1 Upstream dependencies

- Own Postgres `care_db` — links, invites, outbox. Failure → fail closed, 503 (baseline matrix).
- Identity `GET /v1/users/{id}` — directory lookups for displayName + email matching. Timeout 3 s, 1 retry; 60 s caller-side cache per Map 3 ticket 09; on cache miss + Identity down → fail closed 503 (required DTO/authz fields).
- `broker_db` event transport via `@medo/eventing` — outbox publish + `AccountDeleted` consumption; built-in retry → `dead_letters` after 5 attempts.
- No direct external providers: Care never calls Resend/web-push/R2 — Notification owns all delivery; invite links are strings, not fetched resources.

### 11.2 Downstream dependents

- Notification Service — all 5 Care events (invite email via `CareLinkInviteCreated`; feed rows + recipient mapping via the other four).
- Identity Service — `GET /v1/care/patients/{id}/links` inside the Patient deletion check (fail-closed dependency, FR-IDT-033).
- Schedule & Dose, Medicine, Gamification — `check-link` on every patient-scoped call; `patients/{id}/links` for recipient/ownership questions.
- Combined frontend — all 8 public Care routes via gateway (Care Links management screen).
- API gateway (Caddy/nginx) — pass-through proxy; public-route table must list Care routes (Map 3 ticket 05).

### 11.3 Ordering constraints

- Invite accept requires an existing verified Caregiver account (Map 1 ticket 07 — signup resumes at invite); Care has no dependency on signup completion beyond session validity at accept time.
- `AccountDeleted` processing must complete link-ending before consumers rely on check-link — event ordering is at-least-once; consumers invalidate on `CareLinkEnded`.
- Deploy order unconstrained: Care tolerates Identity/broker outages via fail-closed errors and outbox retry.
- Consumers must treat all Care events as idempotent (at-least-once delivery).

## 12. Success metrics

| Goal | Metric | Instrumentation | Guardrails |
|---|---|---|---|
| G-1 | Invite creation success rate; resend-cap rejection rate | `/metrics` counters on invite routes | Zero invites created with duplicate pending/active conflict bypass |
| G-2 | Invite→accept conversion rate; accept rejection breakdown (expired/wrong-email/wrong-role) | counters on accept route + Sentry | Wrong-email accepts = 0 (authz invariant) |
| G-3 | Link-end latency (end → inactive check-link) | integration test + `/metrics` | p95 < 200 ms internal class; zero stale-active answers from Care itself |
| G-4 | check-link p95; positive-answer freshness | `/metrics` on check-link | p95 < 200 ms; Care itself never serves cached state |
| G-5 | Deletion-block correctness: patient deletes refused iff active links; `AccountDeleted` link-ending completeness | counters + audit log | Zero orphaned active links post-deletion |
| G-6 | Expired-invite acceptance attempts blocked; `CareLinkInviteExpired` exactly-once rate | request-time rejection counter + event counter | Zero expired-invite accepts; zero duplicate expiry events |

## 13. Assumptions and constraints

- Locked decisions cited, not re-decided: invite rules (feature-list §7: single-use, 7 d, 3 resends/24 h, cancel, fresh-cycle, decline-silent, email-only-for-invite); authorization matrix (feature-list §3: caregiver parity, either-side end, instant revoke, deletion-block); contract conventions (service-catalog.md); JWT/internal-authn mechanics (Map 3 t06); rate limits + cache-invalidation events (Map 3 t09); notification prefs owned by Notification (Map 3 t10).
- Technical constraints already decided: Node.js + TypeScript + Fastify + Drizzle (Map 3 t01); self-hosted PostgreSQL one container/six logical DBs (Map 3 t03); Docker Compose on EC2, Vercel frontend (Map 3 t02); Postgres outbox eventing via `@medo/eventing` (Map 3 t07).
- This PRD assumes the Architecture Standard's four-layer backend structure and one-combined-frontend topology; it does not re-decide them.
- Domain selection (`app.<domain>`/`api.<domain>`) remains map fog — non-blocking; `inviteLink` base URL is env config (OQ-CAR-01).

## 14. Glossary and terminology

Terms used → `GLOSSARY.md` anchors: **Patient**, **Caregiver**, **Care Link**, **Care Link Invite**.

Avoid-list compliance: no "friend/request/connection" for Care Link or invite; no "user/account/member" for Patient/Caregiver in normative text ("account" used only for the Identity-owned aggregate, matching catalog usage); no "alarm/alert" for Reminder (not referenced — Care emits no reminders).

New technical terms (flagged `proposed-glossary-entry` for HLD/LLD clarity):

- **check-link** — the synchronous internal authorization query `GET /v1/care/check-link` answering whether an active Care Link exists for a patient+caregiver pair.
- **Invite token** — the single-use locator embedded in `inviteLink`; hashed at rest, never authorization by itself.
- **Fresh cycle** — a new invite attempt after decline/expiry/cancel, with new 7-day window and resend cap.
- **Invite attempt** — one pending invite's lifecycle from creation to terminal state.

## 15. Traceability matrix

| Need (feature-list §) | Goal | Story | FR/NFR | Contract(s) | Verification |
|---|---|---|---|---|---|
| §1 roles (Patient/Caregiver) | G-1, G-2 | US-CAR-01…04 | FR-CAR-001…014, NFR-CAR-04 | invite + accept/decline routes | integration + contract tests |
| §3 caregiver parity authz | G-4 | US-CAR-07 | FR-CAR-023…025, NFR-CAR-04 | `check-link`, `patients/{id}/links` | contract tests |
| §3 either-side unlink + instant revoke | G-3 | US-CAR-06 | FR-CAR-021, 022, NFR-CAR-01 | `links`, `links/{id}/end`, `CareLinkEnded` | integration tests |
| §3 deletion-block interplay | G-5 | US-CAR-10 | FR-CAR-024, 026, 027, NFR-CAR-05 | `patients/{id}/links`, `AccountDeleted`, `CareLinkEnded` | integration tests (Identity stubbed) |
| §7 invite lifecycle rules | G-1, G-6 | US-CAR-01…05, 09 | FR-CAR-001…020, NFR-CAR-06 | all invite routes + 3 invite events | integration tests |
| §7 notification surfaces (email/in-app/banner) | G-2 | US-CAR-08 | FR-CAR-003, 009, 011, 013, 015, 017, 019, 022, 027 | 5 published events | contract tests |
| §7 pending-invite visibility | G-5 | US-CAR-05 | FR-CAR-028 | `GET /v1/care/invites` | contract test |
| Platform NFRs | — | — | NFR-CAR-01…06 | `/metrics`, `/health`, `/ready` | metric checks + smoke tests |

## Appendix A. Alternatives considered

- **Sync call to Notification for invite email** — rejected Map 2 ticket 02 Q1: invite creation must succeed during Notification downtime; event-driven retry via outbox chosen.
- **Stored link-state copies in consumer services** — rejected Map 2 ticket 02 Q2 + Map 3 ticket 09: single source of truth + check-link; only positive ~15 s consumer cache permitted.
- **Invite token as authorization** — rejected Map 2 ticket 07 conventions: token is locator only; accept/decline require session + email match.
- **Separate `InviteCancelled`/`InviteAccepted` events** — rejected Map 2 ticket 02 Q3: cancel is silent (no event); accept always creates a link so `CareLinkCreated` subsumes it.
- **Negative check-link caching** — rejected Map 3 ticket 09: only positive answers cached ~15 s; negatives + invite state never cached (instant-revoke semantics).
- **Timed purge job for terminal invites** — rejected: `scheduled-jobs.md` fixes Care's job inventory at one sweep; retention handled by `AccountDeleted` + natural expiry.

## Appendix B. HLD-readiness checklist result

- Result: **pass**
- Date: 22-11-26 02-40-44 UTC (re-checked after contract amendment; approved same timestamp)
- Checker: Devin (self-check vs `prd-standard.md` §7 + `prd.schema.json`)
- Conditions: none — OQ-CAR-02 resolved via `service-catalog.md` amendment (user-approved 2026-11-22); OQ-CAR-01/03/04 non-blocking.
