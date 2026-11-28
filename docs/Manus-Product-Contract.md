# Manus product contract (P0)

Audited commit: `0b1e225f02f5abbc932ae9984290af3b6ce2ebf9`. Companion documents: `docs/Manus-P0-Audit.md` (evidence and line references) and `docs/Manus-P0-Demo-Seed.md`.

This document states the contract that P1–P8 build against, as the code actually behaves today. It is descriptive. Nothing here authorises a change. Where a later prompt needs different behaviour, that is a Level-3 item for the Owner.

## 1. Binding laws and their enforcement points

AGENTS.md binds. Read "Codex" as Engineer and "Muse" as Reviewer.

| Law | Enforced today at | Test coverage |
|---|---|---|
| 1. No scores, percentages, rankings or counts to clients | Fixed projections `publicPerson` (`lib/discovery.ts:58-82`) and `openNow` (`lib/open-now.ts:59-64`). Neutral 409 for every limit (`lib/connection-service.ts:16-18`). `recommendations` is never read. | Payload-key tests in `tests/discovery.test.mjs`, `tests/show-mode.test.mjs` |
| 2. Rejection is never visible | Later writes only the recipient-private decision (`connection-service.ts:359-363`). The sender projection maps declined to pending, then to expired at the original expiry (`prisma/migrations/202611150006_discovery/migration.sql:59-70`). Extension "Later" is a no-op (`lib/arc-service.ts:235-236`). | `tests/connections.test.mjs` (SQL). The rendered timelines in `tests/connections.browser.mjs` are currently FAILING on a stale selector (audit ID-1, blocker B-3). |
| 3. Grounded content only | `evidence()` quotes consented topics verbatim (`discovery.ts:28-57`). `buildArc` uses only answers, consented topics and goals (`lib/arc.ts:32-117`). | `tests/arc.test.mjs`, `tests/discovery.test.mjs`. Open ruling: audit UH-1 (branch 5). |
| 4. LLM | No LLM code exists. | — |
| 5. Email-code accounts | Organiser and account routes require a non-anonymous, email-confirmed identity (`lib/http.ts:10-29, 93-124`). Show Mode is the owner-approved anonymous exception limited to DEMO26 (audit PLV-1). | `tests/identity.test.mjs`, `tests/show-mode.test.mjs` |
| 6. Event-scoped, expiring data | Every service call does `member(auth, event)` plus `active(event)` (`lib/service.ts:135-170`). RLS lets browser roles read their own rows only (audit §8). Contacts are released only on mutual exchange plus both opt-ins (`arc-service.ts:95-108`). | `tests/database.test.mjs`, `tests/entry.test.mjs`, `tests/arc.test.mjs` |
| 7. Face-to-face first | No chat or messaging routes exist (`lib/http.ts`). | — |

## 2. Identities

| Identity | How created | Can do |
|---|---|---|
| Email account | Supabase email OTP (`app/components/email-login.tsx`) | Organiser routes (create event or judges demo, check-in, stations, meeting points), and joining any active event by code |
| Show Mode visitor | `signInAnonymously()` plus `POST /api/show/entry {email}` (`app/components/attendee-login.tsx:20-27`) | Only `POST /api/show/join {code:"DEMO26"}` and participant routes in DEMO26 (`lib/http.ts:93-138`) |
| Persona | `users` row with `auth_id` NULL (`lib/show-seed.ts`) | Nothing. Personas cannot respond to requests. |

## 3. API contract (current; changes are Level 3)

All routes live under `/api/` and go through `lib/http.ts`. Unless noted, each needs `Authorization: Bearer <Supabase access token>`. Every response is `Cache-Control: no-store`. Errors are `{error}` with status 400/401/403/404/409/410/413/500.

| Method and path | Service | Notes |
|---|---|---|
| `GET events/:idOrCode` | `EntryService.basics` | No auth |
| `GET events/:code/questions` | `EntryService.questions` | No auth, active only |
| `POST show/entry`, `GET show/event`, `POST show/join` | `ShowService` | Anonymous only. Seeds DEMO26 on each call. |
| `POST events` | `create` | Email account. `{name, endsAt?}` or `{demo:true}` |
| `POST events/join`, `POST account/resume`, `POST account/profile` | entry | Email account |
| `GET/PUT profile`, `POST questionnaire` | entry | Member |
| `PUT events/:id/availability`, `GET events/:id/open`, `DELETE events/:id/membership` | entry | Member |
| `GET events/:id/organiser`, `POST/GET events/:id/check-in`, `PUT events/:id/meeting-points` | entry and connections | Organiser only |
| `GET discover?tab=for-you\|all\|saved&search=` | `DiscoveryService.list` | Returns `PublicPerson[]` (fixed keys; audit §12) |
| `PUT/DELETE saved/:person`, `GET notifications`, `DELETE notifications/:person` | discovery | Member |
| `GET stations[?manage=true]`, `POST/PUT/DELETE stations[/:id]`, `POST stations/:id/dismiss` | discovery | `manage` and writes are organiser only |
| `GET/POST connections`, `POST connections/code`, `PATCH connections/:id {action: accept\|later\|cancel}` | `ConnectionService` | Rules in §5 |
| `POST sessions/:id/(arrive\|start\|cancel\|late)` | connections | Participant |
| `GET sessions/:id/profile`, `GET/POST sessions/:id/arc`, `PUT/DELETE sessions/:id/note` | discovery and arc | Participant |
| `GET people`, `POST feedback`, `POST blocks`, `POST reports`, `POST qr/resolve` | arc, connections, entry | Member |

## 4. Demo surfaces

- **DEMO26 (shared Show Mode event).** Fixed IDs use the prefix `de002600-0000-4000-8000-…`, defined in `lib/show-seed.ts`. It is seeded idempotently on every Show request (audit §9). It contains six questions, Table 1 and Table 2, two stations, and the personas Alex Morgan and Maya Chen, refreshed open for 24 h. A visitor joins checked in, with the preset profile (role Attendee, goal "Explore something new", help `Ideas`, learn `People`) and 15 minutes of availability (`lib/show-mode.ts:32-70`). Only P1 (baseline) and P8 (final) may touch DEMO26, each time as two real identities.
- **Judges demo event.** An email-account organiser creates it with "Create judges demo" (`app/organiser/page.tsx:70-97`, which calls `EntryService.create` with `demo:true` at `lib/service.ts:184-221`). It gets `is_demo=true`, a random 10-hex code, the question bank and one illustrated meeting point. No personas are seeded. Attendees can copy Alex or Maya fields client-side in the profile editor (`app/components/profile-editor.tsx:111-140`). The organiser must check every attendee in.

## 5. Request and session rules (server-only constants)

The constants are `REQUEST_TTL_MIN=15`, `MAX_PENDING_INCOMING=3`, `RE_REQUEST_COOLDOWN_MIN=30` and `MAX_REQUESTS_PER_HOUR=20` (`lib/connection-policy.ts`).

- Every new request is 5 minutes long (`connection-service.ts:161-162`).
- Sessions can be extended in 5-minute steps up to 20 minutes, and only by mutual agreement (`arc-service.ts:222-246`).
- Every failure is the neutral "Not available right now." These constants must never be rendered or returned as metrics.

## 6. Reason text

There are two independent paths: the Discover `evidence()` function and the stored `shared_reason`. See audit §12. **Why-text and request reasons must come from these code paths and never be hand-written.** P1 seed evidence must quote the actual output.

## 7. Copy governance

Copy named in the pack is used exactly. Existing copy is kept where the pack is silent. Any new user-facing string goes under "Copy proposals" in the PR. Strings already identified as needing a proposal before they can change:

- `app/judges-demo/page.tsx:95-101` (stale)
- `lib/discovery.ts:43-44` (branch 5)
- `lib/connection-service.ts:259-260` (Path B)
- `app/components/attendee-login.tsx:48-51` (label privacy)

## 8. Test-event and test-identity provisioning

**Rules from the pack.** Test writes go only to designated test demo events (`is_demo=true`, never DEMO26). Test identities use `.invalid` labels and display names prefixed "TEST ·". No password, OTP, session token or cookie is ever committed or put in PR evidence.

**What the code allows.**

1. **Test demo events.** This part works. The Owner signs in at `/organiser` with an email code and clicks **Create judges demo**. The Owner returns only the event ID and join code; those are not secrets. Precondition: hosted email-code sign-in must work. The Task 6 review recorded it as broken on 2026-11-14 (audit D-5, blocker B-2), so the Owner must report its current state first.
2. **Test identities in those events.** This part is **BLOCKED as specified.** Show Mode (`.invalid` labels) identities are anonymous, and the code confines anonymous sessions to DEMO26 (`lib/show-mode.ts:33-34`, `lib/http.ts:125-136`). The Owner must choose one of:
   - **Option A (no code change).** Test identities are email-code accounts on Owner-controlled inboxes, for example plus-addresses of one Owner mailbox. Each sign-in is completed in a browser session by the Owner, who types the code. The code never appears in chat, logs or PRs. The Engineer then drives that browser session for the test without extracting tokens. Display names are set to "TEST · …" in the profile form. The Owner checks them in on the organiser page by name search. Limits: an Owner keystroke is needed per identity per session expiry, and email delivery must work. `.invalid` addresses cannot receive codes, so the pack's `.invalid` naming is unusable under this option. The "TEST ·" display-name prefix still applies.
   - **Option B (Level 3, code change).** A separately scoped PR lets anonymous Show sessions join designated test demo events. This is essentially the sandbox mechanism in §9, so if the sandbox is authorised, Option B comes almost free.
   - **Option C (already available, partial).** Automated tests keep using migrated PGlite with fixture identities (`tests/helpers/connections.mjs`), as all current suites do. This covers SQL, RLS and service behaviour, but not hosted Auth or deployment.
3. **Status of affected tests until the Owner decides.** Hosted test writes for P1 (test events), P5, P6 and P7 are **BLOCKED**, with reason "no secure test-identity mechanism for non-DEMO26 test events under current code". PGlite-based tests are unaffected. P1's DEMO26 baseline journey, with two real Show Mode identities, is not blocked by this item.
4. **Cleanup.** The Engineer drafts SQL scoped by verified event ID, and the Owner authorises and runs it. Deleting an `events` row cascades to participants, questions, meeting points, stations, requests, sessions and dependants (FK `ON DELETE CASCADE`, migrations 0001, 0003 and 0006). `users` and `auth.users` rows remain and are cleaned separately by the Owner.

## 9. Sandbox feasibility (analysis only; nothing implemented)

**What exists today.**

- *Show Mode* gives one shared event (DEMO26) to everyone. Each visitor is auto-checked-in with a preset profile. Every visitor sees every other visitor checked in within the last 15 minutes, plus the two personas.
- *Create judges demo* gives an isolated event per organiser, but it needs an email-code organiser account, manual check-in of each attendee, and email-code accounts for attendees. No personas are seeded.

**Smallest change that gives one visitor an isolated demo event a second identity can also join.**

1. Add `POST /api/show/sandbox`, anonymous only. In one transaction it creates an `events` row with `is_demo=true`, a random code, `ends_at = now()+N h`, and **`organizer_id` set to the existing Show host user** `de002600-0000-4000-8000-000000000000`. That makes the host, not the visitor, the organiser, so no organiser privileges reach the visitor.
2. Seed the existing question, meeting-point and station statements, parameterised by event ID. Enrol the persona users. Persona `users` rows are global, and `event_participants` is keyed by (event, user), so the same persona users can be reused across sandboxes without new identities.
3. Join the visitor checked in, as `ShowService.join` does today.
4. Generalise `ShowService.join` to accept DEMO26 **or** the code of an active event whose `organizer_id` is the Show host. Change the gate at `lib/http.ts:132` from `event_code==='DEMO26'` to "is_demo and organised by the Show host". The second identity (another window or device, another label) enters the sandbox code on Choose Event.

**No migration is needed** if "organised by the Show host" is accepted as the sandbox discriminator and the existing `ends_at` is used for expiry (`EntryService.active` already returns 410 after `ends_at`, `lib/service.ts:135-141`). If the Owner prefers an explicit flag, that needs one additive column and migration (Level 3).

**Organiser privileges.** They are not reused or exposed. Sandbox members need no check-in (they are auto-checked-in), stations or meeting-point management. Organiser routes stay email-account-only (`lib/http.ts:93-124`).

**Inbox capacity under isolation.** `MAX_PENDING_INCOMING=3` is per recipient **per event**, so saturation by other visitors disappears. Inside one sandbox, personas still never respond. The visitor can invite each persona once per 15-minute TTL plus 30-minute cooldown, and only the two humans can complete an introduction.

**Guest visibility across sandboxes.** None. Discover, open lists, requests and sessions are all scoped by `event_id`, plus membership (`lib/discovery-service.ts:22-33`, `lib/service.ts:162-170`). A visitor who is a member of both DEMO26 and a sandbox sees each only within its own `eventId`.

**Resource lifecycle, expiry and cleanup.**

- About 1 event row, 6 questions, 1–2 meeting points, 2 stations and around 14 participants (12 personas plus 2 visitors) with their topics and answers, so a few hundred rows per sandbox.
- Expiry uses `ends_at`. After it passes, every route returns 410.
- No scheduler exists, and none may be added (no keep-alive or new infrastructure). Expired sandboxes therefore stay inert until the Owner runs drafted cleanup SQL scoped to `organizer_id = Show host AND is_demo AND ends_at < now() - interval '1 day'`, with verified IDs listed first.

**Abuse prevention.**

- Anonymous sign-ins are cheap. Mitigations, all within existing code patterns:
  - at most one live sandbox per anonymous user (refuse while a live one exists);
  - a global cap on live sandboxes, enforced with a count query server-side, never displayed, and failing with a neutral message (new copy, so a copy proposal);
  - a short `ends_at` (proposed 2 h).
- Supabase's anonymous sign-in rate limits are a project setting the Owner controls.
- No CAPTCHA, because that would be a new dependency.

**How an employer would enter.** Landing → Get started → email label (existing) → Choose Event, which gains a new option "Start a private demo room" (copy proposal). The event home shows the room code with an instruction for the second window (copy proposal). The second window signs in with another label and enters the code.

**Exact files, contracts, permissions and migrations affected.**

- `lib/show-mode.ts`: new sandbox method; join generalised.
- `lib/show-seed.ts`: statements parameterised by event ID.
- `lib/http.ts`: new route; gate at `:125-136`.
- `app/join/page.tsx`: entry option.
- Possibly `app/event/[id]/page.tsx`: show the code.
- `tests/show-mode.test.mjs` and `tests/show-mode.browser.mjs`: new isolation, expiry, cap and gate tests.
- README API contract.
- `lib/` is a protected path and needs naming in the authorising prompt.
- API contract: one new route, and anonymous access widened to Show-host events.
- RLS: unchanged.
- Migrations: none (or one additive column if the Owner prefers an explicit flag).

**Bounded effort estimate.** Roughly **8–12% of the total P0–P8 budget**, which is comparable to P2 or P3. Assumptions: no migration; reuse of the existing seed statements; PGlite tests modelled on `tests/show-mode.test.mjs`; one hosted preview journey with two identities. Uncertainty is moderate to high. The main risks are hosted Anonymous Auth rate limits, and the fact that three of the five browser suites need repair first (blocker B-3). Realistic range 6–15%. This is an estimate, not a measured figure.

**Comparison with keeping the shared two-window demo.**

| | Shared DEMO26 (current) | Per-visitor sandbox |
|---|---|---|
| Code change | None | About 5 files plus tests (Level 3) |
| Interference between concurrent employers | Yes. Everyone sees every visitor from the last 15 minutes, and other visitors can invite them. | None |
| Persona inbox saturation | Yes. 3 pending per persona per 15 minutes across all visitors (audit §10). | Per sandbox only |
| Visitor display-name exposure (audit UH-5) | To all DEMO26 visitors | Only to the room's second identity |
| Data growth | Bounded (one event) | Grows per sandbox until Owner cleanup |
| Abuse surface | Small | New creation endpoint (needs caps) |
| Solves test-identity blocker B-1 | No | Yes (Option B in §8) |

**Decision required (Owner).** Authorise a separately scoped sandbox PR, or decline and keep the shared two-window demo.
