# Manus P0 — Repository audit

| Item | Value |
|---|---|
| Prompt | P0 — Repository audit and product contract (documentation only) |
| Repository | `olrnishi9-ui/icebreak-app` |
| Audited commit | `0b1e225f02f5abbc932ae9984290af3b6ce2ebf9` (`main`, "Hotfix 3 PR #10 review: MERGE") |
| Branch | `manus/p0-audit` |
| Engineer | Manus |
| Audit date | 2026-11-28 |

All line references point at the audited commit. Where the prompt pack makes a claim about the repository, this audit checked it against the code. If the two disagree, the code wins and the disagreement is listed in §15 for the Reviewer.

Finding labels follow the pack: **ID** = implementation defect, **UH** = usability hypothesis, **PLV** = product-law violation. Some findings are factual inventory and have no defect, so they are marked **—**.

---

## 1. Verification run for this audit

Environment: the Manus sandbox (Ubuntu), Node v22.23.4, npm 10.9.9, Chromium at `/usr/bin/chromium`. Everything ran locally. Nothing ran against a hosted deployment, Supabase or Vercel.

| Command | Environment | Result |
|---|---|---|
| `npm ci` | local | PASS (exit 0) |
| `npx prisma generate` | local | PASS (exit 0) |
| `npm run typecheck` (`tsc --noEmit`) | local | PASS (exit 0) |
| `npm test` (`node --import tsx --test tests/*.test.mjs`) | local, PGlite | PASS: 70 tests, 69 pass, 0 fail, 1 skipped. The skip is `tests/hosted.test.mjs`, which needs `TEST_APP_URL`, the public Supabase variables and `TEST_ACCOUNT_TOKEN_A/B`. |
| `NEXT_PUBLIC_SUPABASE_URL=https://meetmates-test.invalid NEXT_PUBLIC_SUPABASE_ANON_KEY=test-public-key npm run build` | local | PASS (exit 0) |
| `TEST_BROWSER_URL=http://127.0.0.1:3000 npm run test:browser` (runs `tests/show-mode.browser.mjs`) against `npx next start -H 127.0.0.1 -p 3000` | local, Chromium, PGlite, fixture Auth | PASS: 1/1 |
| `TEST_BROWSER_URL=… npm run test:connections:browser` | same | **FAIL**: 0/1. Timeout at `tests/connections.browser.mjs:113-116` waiting for the button `Invite to chat` and then `select` value `10`. See §14, ID-1. |
| `TEST_BROWSER_URL=… npm run test:arc:browser` | same | **FAIL**: 0/1. Same stale selector at `tests/arc.browser.mjs:100`. See §14, ID-1. |
| `TEST_BROWSER_URL=… node --import tsx --test tests/discovery.browser.mjs` (no npm script) | same | PASS: 1/1 |
| `TEST_BROWSER_URL=… node --import tsx --test tests/identity.browser.mjs` (no npm script) | same | **FAIL**: 0/1. Timeout waiting for the label `Event code` (pre-Show-Mode entry flow). See §14, ID-1. |
| Seed harness `node --import tsx work/seed-check.mjs` (git-ignored scratch file, not committed) | local, PGlite, real HTTP handler | PASS. Output reproduced in `docs/Manus-P0-Demo-Seed.md`. |

The browser scripts write screenshots into `docs/screenshots/task5a/`, `task5b/` and `task6-show/`. Those files are existing review history, so every overwritten screenshot was restored with `git checkout -- docs/` after the runs. This PR changes no screenshot.

---

## 2. UI source tree: file inventory (P2 checker scope)

Every folder that holds UI source is listed here. This is the scope the P2 checker should cover.

| Folder | Files (lines) | Purpose |
|---|---|---|
| `app/` | `layout.tsx` (15), `page.tsx` (46), `globals.css` (243) | Root layout, landing page, global styles and Tailwind theme |
| `app/components/` | `attendee-login.tsx` (54), `bottom-nav.tsx` (51), `check-in.tsx` (217), `connection-flow.tsx` (439), `conversation.tsx` (612), `discover.tsx` (304), `email-login.tsx` (119), `matched-profile.tsx` (108), `meeting-point-editor.tsx` (102), `personal-qr.tsx` (51), `profile-editor.tsx` (374), `shared.tsx` (66), `station-editor.tsx` (146) | Shared UI components |
| `app/event/[id]/` | `page.tsx` (523) | Event home: Home, Discover, Requests, Matches and Profile tabs |
| `app/join/` | `page.tsx` (74) | Choose Event (Show Mode) |
| `app/join/[code]/` | `page.tsx` (117) | Invitation and profile entry for an event code |
| `app/judges-demo/` | `page.tsx` (106) | Presentation guide |
| `app/organiser/` | `page.tsx` (105) | Create an event or a judges demo |
| `app/organiser/[id]/` | `page.tsx` (104) | Organiser invitation, check-in, stations and meeting points |
| `app/qr/[id]/[token]/` | `page.tsx` (77) | Personal QR follow-up |
| `app/sign-in/` | `page.tsx` (12) | Show Mode attendee sign-in |
| `public/` | `demo-meeting-point.svg` (1 line) | Illustration, which also contains colour literals |

These are not UI folders, but UI files import from them, so the P2 checker should know about them:

- `app/api/[...path]/route.ts` (17) is the API entry point. It is a protected path.
- The `lib/` modules imported by UI files are `supabase.ts` (15 imports, `"use client"`), `types.ts` (6), `connections.ts` (5), `discovery.ts` (3), `demo-personas.ts` (2), `arc.ts`, `arc-client.ts`, `arc-service.ts` (type only), `open-now.ts`, `database.ts` and `http.ts` (the last two only from the API route). `lib/` is a protected path.

---

## 3. Colour and size literal inventory

The theme tokens are defined in `app/globals.css:2-6` (`@theme`): `--color-primary #0b7a55`, `--color-mint #eaf6ef` and `--color-ink #163c30`. A second set of custom properties sits in `app/globals.css:8-16` (`--ink`, `--muted`, `--paper`, `--wash`, `--line`, `--accent`), but **no `var(--…)` reference exists anywhere in `app/`**. That second set is dead code (—, reported for P2).

### 3.1 Hex colour literals outside the `@theme` and `:root` definitions

| Literal | Locations (file:line) | Note |
|---|---|---|
| `#D4E6DC` (line) | `globals.css:69, 83, 117, 197, 215, 227`; `conversation.tsx:201`; `discover.tsx:285`; `station-editor.tsx:31` | Duplicates the unused `--line` |
| `#49695D` (muted) | `globals.css:95, 123, 129, 170, 230` | Duplicates the unused `--muted` |
| `#075C40` (dark primary) | `globals.css:126, 173, 233`; `shared.tsx:55` | No token |
| `#87AA98` (input border) | `globals.css:56, 133` | No token |
| `#F8FCFA` (input bg) | `globals.css:56` | No token |
| `#BBE6D0` (selection) | `globals.css:78` | No token |
| `#DCEFE7` (pale track) | `profile-editor.tsx:104`; `shared.tsx:55`; `discover.tsx:242` | No token |
| `#0B7A55` | `profile-editor.tsx:104` (`bg-[#0B7A55]`) | Duplicates the `primary` token |
| `#5BE3B0` (accent mint) | `shared.tsx:32`; `public/demo-meeting-point.svg:1` | No token |
| `#FFF4E7` / `#E4C6A7` / `#70411A` (warm notice) | `globals.css:158` | No token |
| `#163c3006`, `#163c3008` (shadows) | `globals.css:117, 227` | Alpha variants of ink |
| `#0B7A55`, `#EAF6EF`, `#163C30`, `#5BE3B0` | `public/demo-meeting-point.svg:1` | Inside the SVG asset |

The default Tailwind palette appears only as `bg-white` (`connection-flow.tsx:234`, `discover.tsx:125`, `event/[id]/page.tsx:192`, `globals.css:83, 117, 133, 227`) and `text-white` (`event/[id]/page.tsx:188`, `globals.css:45, 89, 149`). No other default palette class is used.

### 3.2 Size literals

| Literal | Locations |
|---|---|
| `text-[13px]` | `connection-flow.tsx:242, 325`; `conversation.tsx:206`; `discover.tsx:31, 50, 135, 289`; `event/[id]/page.tsx:189, 192, 202, 374`; `globals.css:95, 126, 129, 173, 230` |
| `text-[15px]` | `conversation.tsx:192`; `discover.tsx:27, 47`; `event/[id]/page.tsx:363, 371`; `globals.css:66` |
| `text-[17px]` | `globals.css:33, 72, 123` |
| `text-[19px]` | `globals.css:30` |
| `text-[24px]` | `matched-profile.tsx:48`; `globals.css:86, 191` |
| `text-[28px]` / `md:text-[48px]` | `globals.css:27, 107` |
| Named sizes | `text-base` (`globals.css` ×2), `text-xl` (`globals.css` ×2, `shared.tsx` ×1) |
| Shadows and spacing | `shadow-[0_5px_20px_#163c3006]` (`globals.css:117`), `shadow-[0_-5px_24px_#163c3008]` and `pb-[max(8px,env(safe-area-inset-bottom))]` (`globals.css:227`) |
| QR raster sizes | `personal-qr.tsx:13` (width 320, margin 4); `organiser/[id]/page.tsx:27-28` (width 360, margin 4), `:67-68` (`width={360} height={360}`) |

Label: — (inventory). Consolidating these literals into tokens is design-token work, which is Level 3 and belongs to P2.

---

## 4. Dependency inventory (`package.json`, resolved from `package-lock.json` v3, 216 packages)

| Package | Range | Resolved | Kind |
|---|---|---|---|
| `@prisma/client` | ^6.19.0 | 6.19.3 | runtime |
| `@supabase/supabase-js` | ^2.119.0 | 2.119.0 | runtime |
| `next` | ^16.0.0 | 16.4.6 | runtime |
| `qrcode` | ^1.5.4 | 1.5.4 | runtime |
| `react` / `react-dom` | ^19.2.0 | 19.3.1 | runtime |
| `@electric-sql/pglite` | ^0.3.0 | 0.3.16 | dev |
| `@tailwindcss/postcss` / `tailwindcss` | ^4.1.0 | 4.3.5 | dev |
| `@types/node` | ^24.0.0 | 24.19.2 | dev |
| `@types/qrcode` | ^1.5.6 | 1.5.6 | dev |
| `@types/react` / `@types/react-dom` | ^19.2.0 | 19.3.0 | dev |
| `jsqr` | ^1.4.0 | 1.4.0 | dev |
| `playwright-core` | ^1.65.1 | 1.65.1 | dev |
| `prisma` | ^6.19.0 | 6.19.3 | dev |
| `tsx` | ^4.20.0 | 4.23.15 | dev |
| `typescript` | ^5.9.0 | 5.9.3 | dev |

`engines.node` is `>=22`. Neither `.github/` nor `vercel.json` exists in the repository. Both are listed as protected paths, but there is nothing at either path today.

---

## 5. Exact npm scripts (confirmed)

| Purpose | Script | Command |
|---|---|---|
| Typecheck | `npm run typecheck` | `tsc --noEmit` |
| Unit and SQL tests | `npm test` | `node --import tsx --test tests/*.test.mjs` |
| Browser (Show Mode) | `npm run test:browser` | `node --import tsx --test tests/browser.smoke.mjs`, which imports `show-mode.browser.mjs` |
| Browser (connections) | `npm run test:connections:browser` | `node --import tsx --test tests/connections.browser.mjs` |
| Browser (arc) | `npm run test:arc:browser` | `node --import tsx --test tests/arc.browser.mjs` |
| Build | `npm run build` | `prisma generate && next build` |
| Migrations | `npm run db:migrate` | `prisma migrate deploy` |
| Seed | `npm run db:seed` | `prisma db seed`, which runs `tsx prisma/seed.ts` |

`tests/discovery.browser.mjs` and `tests/identity.browser.mjs` have **no npm script** (—). The browser tests need a running production build at `TEST_BROWSER_URL`. `show-mode.browser.mjs:10` defaults to `http://localhost:3001` and the others default to `http://127.0.0.1:3000`. They also need Chromium at `CHROMIUM_PATH` or `/usr/bin/chromium`. Note that `discovery`, `identity` and `show-mode` hard-code `/usr/bin/chromium`.

---

## 6. Environment variables read by the code (names only)

| Variable | Read at | Scope |
|---|---|---|
| `DATABASE_URL` | `prisma/schema.prisma:8` | server |
| `DIRECT_URL` | `prisma/schema.prisma:9` | server (migrations) |
| `NEXT_PUBLIC_SUPABASE_URL` | `lib/supabase.ts:5`, `lib/http.ts:11` | public and server |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `lib/supabase.ts:6`, `lib/http.ts:12` | public and server |
| `ALLOW_DEMO_SEED` | `prisma/seed.ts:5` | seed script only; must never be set in Vercel |
| `TEST_APP_URL`, `TEST_ACCOUNT_TOKEN_A`, `TEST_ACCOUNT_TOKEN_B` | `tests/hosted.test.mjs:4-8` | tests |
| `TEST_BROWSER_URL` | `tests/*.browser.mjs` | tests |
| `CHROMIUM_PATH` | `tests/arc.browser.mjs:28`, `tests/connections.browser.mjs:19` | tests |

`.env.example` documents `DATABASE_URL`, `DIRECT_URL`, `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` and `TEST_APP_URL`. It does not document `ALLOW_DEMO_SEED`, `TEST_ACCOUNT_TOKEN_A/B`, `TEST_BROWSER_URL` or `CHROMIUM_PATH` (UH, minor documentation gap).

---

## 7. Migration history (`prisma/migrations/`, provider `postgresql`)

| # | Directory | Content |
|---|---|---|
| 1 | `202611140001_foundation` | Enums. Tables `users`, `events`, `event_participants`, `questions`, `answers`, `user_interests`, `user_contacts`, `connection_requests`, `connection_request_decisions`, `recommendations`, `interactions`, `feedback`. FKs and checks. `app_private.current_user_id()`. Answer and feedback validation triggers. RLS on every table (§8). |
| 2 | `202611140002_entry_flow` | Per-event `display_name`, `goal`, `field`, `fun_fact` (+ visibility flags), `setup_complete`, `opened_at` on `event_participants` |
| 3 | `202611140003_connections` | `short_code`. Request `duration`, `shared_reason`, `kind`, `withdrawn`. Tables `meeting_points`, `sessions`, `blocks`, `reports`. `unique_pending_pair` trigger. `request_projection` and `public.own_connections`. Revokes raw request SELECT. |
| 4 | `202611140004_arc` | Session arc columns and `close_reason`. Column-level SELECT grant on `sessions`. `session_choices`, `session_notes`. Drops `feedback_read`. Nullable feedback scales. |
| 5 | `202611150005_meetmates` | `events.is_demo`, `events.interest_tags`. Profile columns `role`, `organization`, `industry`, `introduction`, `photo`, `networking_goals`, `profile_saved`, `checked_in_at`, `qr_token`. `users.is_guest` default false. |
| 6 | `202611150006_discovery` | `saved_people`, `stations`, `station_dismissals`, `discovery_dismissals`, `session_extensions`. Durations 5/10/15/20. Feedback `reasons` and `private_note`. Feedback has no SELECT policy. `request_projection` replaced. |
| 7 | `202611150007_show_mode` | `users.demo_email_label varchar(254) NOT NULL DEFAULT ''` |

---

## 8. RLS policy list

Every application table has `ENABLE` and `FORCE ROW LEVEL SECURITY`. The browser roles (`anon`, `authenticated`) have no INSERT, UPDATE or DELETE grant on any table. All writes go through the trusted server (Prisma) after authorisation in `lib/`.

| Table | `authenticated` grant | Policy (SELECT) | Source |
|---|---|---|---|
| `users` | SELECT | `users_read`: `id = current_user_id()` | 0001:179-183 |
| `events` | SELECT | `events_read`: organiser, or a member of the event | 0001:184-188 |
| `event_participants` | SELECT | `event_participants_read`: own row only | 0001:189-193 |
| `questions` | SELECT | `questions_read`: member of the event | 0001:194-198 |
| `answers` | SELECT | `answers_read`: own rows | 0001:199-203 |
| `user_interests` | SELECT | `user_interests_read`: own rows | 0001:204-208 |
| `user_contacts` | SELECT | `user_contacts_read`: own rows | 0001:209-213 |
| `connection_requests` | none (revoked 0003:56) | `connection_requests_read` exists, but there is no grant, so it is unreachable | 0001:214-218, 0003:56 |
| `connection_request_decisions` | none (revoked 0003:56) | `…_decisions_read` exists, unreachable | 0001:219-223 |
| `recommendations` | none | none | 0001:224-226 |
| `interactions` | SELECT | `interactions_read`: participant | 0001:227-231 |
| `feedback` | SELECT, but no policy, so zero rows | `feedback_read` dropped at 0004:29 | 0006:40-41 |
| `meeting_points` | SELECT | `points_read`: member of the event | 0003:83-87 |
| `sessions` | column-level SELECT (excludes `close_reason`, `resume_position`) | `sessions_read`: participant | 0003:88-92, 0004:8-9 |
| `blocks`, `reports` | none | none | 0003:93-97 |
| `session_choices` | SELECT | `own_choice` | 0004:21-27 |
| `session_notes` | SELECT | `own_note` | 0004:21-28 |
| `saved_people` | SELECT | `own_saved` | 0006:42-54 |
| `stations` | SELECT | `event_stations`: member of the event | 0006:57 |
| `station_dismissals` | SELECT | `own_station_dismissals` | 0006:55 |
| `discovery_dismissals` | SELECT | `own_discovery_dismissals` | 0006:56 |
| `session_extensions` | none | none | 0006:50-52 |

The SECURITY DEFINER functions are `app_private.current_user_id()` (granted to `authenticated`), `app_private.request_projection()` (revoked from all browser roles) and `public.own_connections(e)` (granted to `authenticated`, and active events only).

Label: —. No RLS defect was found. Note that the server uses Prisma with the database owner role, so RLS constrains only direct browser-role access. Authorisation for API traffic is in `lib/service.ts` (`member`, `organiser`) and the gate in `lib/http.ts:78-138`.

---

## 9. Show Mode seed: which copy runs, and the operational difference

**Which copy runs.** The runtime copy is `lib/show-seed.ts` (`showSeedStatements`, 17 statements). It is imported only by `lib/show-mode.ts:3` and executed in `ShowService.seed()` (`lib/show-mode.ts:9-13`), inside a transaction, on every `POST /api/show/entry`, `GET /api/show/event` and `POST /api/show/join` (`lib/http.ts:78-92`). `prisma/show-seed.sql` is never executed by the application, by `prisma db seed` (which runs `prisma/seed.ts` → `prisma/seed.sql`, the HELLO26 seed) or by migrations. The only code that touches it is the test `tests/show-mode.test.mjs:145-153`, which asserts that every runtime statement appears verbatim in the SQL file.

**Content difference.** There is none. A statement-by-statement comparison, whitespace-normalised, found 17 = 17 with zero differences.

**Pack claim checked.** *"The SQL is insert-only; the TypeScript refreshes attendee availability."* **This does not match the code.** Both copies contain the identical persona upsert `ON CONFLICT(event_id,user_id) DO UPDATE SET availability_status='open',available_until=EXCLUDED.available_until` (`lib/show-seed.ts:14, 18`; `prisma/show-seed.sql:31, 39`). If both were run, both would refresh persona availability to `now()+24h`.

**The actual operational difference.** The TypeScript copy runs automatically, lazily and on every Show Mode request. That keeps Alex Morgan and Maya Chen open indefinitely, provided any visitor hits a Show route at least once every 24 hours. The SQL copy is a manual, optional equivalent wrapped in `BEGIN/COMMIT` that nothing runs. The SQL header comment (`prisma/show-seed.sql:1`) says it is "run transactionally by the Show Mode server route". That is inaccurate: the route runs the TypeScript array (ID-2, comment only, in a protected path). The Task 6 review (`Codex-Task6-PR9-Review.md`) also says the seed runs "from `prisma/show-seed.sql` statements". That is historical wording and is not rewritten here.

Neither copy refreshes `checked_in_at` or `opened_at`. The persona refresh uses the database's `now()`, not the injected service clock (—).

---

## 10. Request constants

From `lib/connection-policy.ts:1-5` (server-only):

| Constant | Value | Used at |
|---|---|---|
| `REQUEST_TTL_MIN` | 15 | `lib/connection-service.ts:269` (expiry of a new request) |
| `MAX_PENDING_INCOMING` | 3 | `lib/connection-service.ts:239-251` |
| `RE_REQUEST_COOLDOWN_MIN` | 30 | `lib/connection-service.ts:224-231` |
| `MAX_REQUESTS_PER_HOUR` | 20 | `lib/connection-service.ts:243-251` |

Every limit fails with the same neutral 409 "Not available right now." (`connection-service.ts:16-18`), so no limit is disclosed as a metric (Law 1 and Law 2 hold).

`MAX_PENDING_INCOMING` counts pending, unexpired, non-withdrawn requests to the recipient. It does **not** exclude requests the recipient has answered with Later (`connection-service.ts:239-242`). A recipient who chooses Later therefore still has that slot occupied until it expires (—, by design for timing-indistinguishability).

**Shared DEMO26 consequence.** Personas never respond, because they have no Auth identity (`lib/show-seed.ts:1`). Once three visitors invite Alex Morgan within 15 minutes, every further invitation to Alex fails with "Not available right now." until one expires. After that, each visitor/persona pair also has a 30-minute cooldown (`connection-service.ts:224-231`). Label: UH (shared-demo capacity), material to the sandbox analysis in product contract §9.

---

## 11. Conversation timer: elapsed source

The server is authoritative. `ArcService.view` computes `elapsed = max(0, now() − sessions.started_at)` with the injected server clock, and returns 0 when the session is closed (`lib/arc-service.ts:116-120`). `started_at` is written by the server (`connection-service.ts:300-310`, `:401-414`).

The client interpolates between polls: `elapsed = view.elapsed + max(0, Date.now() − receivedAt)`, where `receivedAt` is reset to `Date.now()` on each server response (`app/components/conversation.tsx:47-61, 132-133`). A 1 s tick drives repaint (`:51`) and a 3 s poll re-syncs (`:88`). Display: "N min together · M min remaining" (`conversation.tsx:192-206`). Card offers use the server's `elapsed` and thresholds of 0.25, 0.55 and 0.8 of duration (`arc-service.ts:121-135, 177`). Label: — (no defect found). A device clock jump affects at most one poll interval.

---

## 12. The two reason code paths

| | Path A: Discover `evidence()` | Path B: stored `shared_reason` |
|---|---|---|
| Code | `lib/discovery.ts:28-57` | `lib/connection-service.ts:252-260` |
| When | Computed live per viewer on every Discover, notification and matched-profile call | Computed once when the request is sent, from the **sender's** perspective, stored on `connection_requests.shared_reason` (`:261-271`) and copied to `sessions.shared_reason` on accept (`:299-313`) |
| Inputs | Consented `help` (offers), `learn` (seeks) and `interest` (tags) topics; `networking_goals`; `goal` | First shared non-skipped answer by question position (option text); otherwise `goal` equality |
| Output | `Shared goal: “…”.`, `You’re looking for “…”; they offer “…”.` and so on | Bare option text (for example `Morning`), `You're both here to <goal>`, or `<sender goal> · <recipient goal>` |
| Rendered | `discover.tsx:47`, `matched-profile.tsx:87` | Request cards on both tabs, `connection-flow.tsx:324`. Projected on `MeetSession.sharedReason` (`connection-service.ts:140`) but not rendered anywhere in `app/`. |

**`evidence()` has six why-templates, not four** (`discovery.ts:35-45`):

1. Seek match
2. Offer match
3. Shared goal, meaning a common networking goal or an equal `goal` line
4. Shared tag
5. **Unmatched pair**: when nothing else matches, but the viewer has a seek and the other person has an offer, it renders `You’re looking for “<viewer seek[0]>”; they offer “<their offer[0]>”.` even though the two values differ
6. Intentions fallback: `Their goal: “…”.`

The pack names four branches (seek/offer, shared goal, shared tag, intentions fallback). Branch 5 is an extra branch the pack does not mention, reported to the Reviewer (§15 D-3).

Findings:

- **UH-1 / possible PLV (Law 3, Reviewer and Owner to rule).** Branch 5 uses the same sentence shape as a genuine match, so it can read as complementarity that does not exist. Both quoted values are verbatim and consented, so no fact is fabricated, but the pairing is implied. It fires for the default Show Mode visitor (seeks `People`, offers `Ideas`; `lib/show-mode.ts:60-67`) against 6 of the 12 proposed seed attendees (see the seed document). Classified as UH pending a ruling. A copy change would be Level 3.
- **UH-2.** Paths A and B can disagree for the same pair. Discover says `Shared interest: “Research”.` while the request card says `Morning`. The bare option text has no framing.
- **UH-3.** Path B copy: `You're both here to Explore something new` capitalises the goal mid-sentence and uses an ASCII apostrophe (`connection-service.ts:259`), while Path A uses `’` (`discovery.ts:36`). The `A · B` form is in sender order and is shown unchanged to the recipient.
- **UH-4.** The For-you ranking (`discovery.ts:120-128`) puts goal match before seek/offer complementarity, but the why-text (`:35-45`) puts seek/offer before goal. As a result, a seek match can rank below a goal-only match.

---

## 13. Organiser page: count-style output about people

Checked: `app/organiser/page.tsx`, `app/organiser/[id]/page.tsx`, `app/components/check-in.tsx`, `station-editor.tsx` and `meeting-point-editor.tsx`. **No count, total, percentage or ranking of people is rendered.**

- Check-in renders a per-name notice `"<name> is checked in."` (`check-in.tsx:45`) and a name-search result list with a per-row `Checked in` state (`check-in.tsx:197-205`). The server caps results at 30 (`lib/service.ts:299`, `LIMIT 30`), and the cap is never displayed.
- `meeting-point-editor.tsx:52` renders `Point {i + 1}`, which numbers places, not people.

Elsewhere, `profile-editor.tsx:98` renders "Your profile · N of M" (form steps), and `event/[id]/page.tsx:181` renders "People here have chosen to be open to chat." (no number). Label: —, no Law 1 finding.

---

## 14. Additional findings

| ID | Label | Finding | Reference |
|---|---|---|---|
| ID-1 | Implementation defect (tests) | Three browser suites are stale against the current UI. `connections.browser.mjs` and `arc.browser.mjs` click `Invite to chat` and select duration `10` (requests are now 5 minutes only, `connection-service.ts:161-162`). `identity.browser.mjs` expects the pre-Show-Mode `Event code` field. `connections.browser.mjs` contains Law 2 rendered-indistinguishability timelines, so a **product-law browser test currently cannot run to completion**. Under the standing rules the fix goes in a separate PR with written reasoning. It is not fixed here. | `tests/connections.browser.mjs:113-118`, `tests/arc.browser.mjs:100`; Task5A-Validation recorded PASS before Task 5B |
| ID-2 | Implementation defect (comment) | The header of `prisma/show-seed.sql` says the route runs it. The route actually runs `lib/show-seed.ts`. | `prisma/show-seed.sql:1-2` |
| ID-3 | Implementation defect (copy, stale) | The judges guide says "Station suggestions and new-person notifications are reserved for the next release", but both exist (`discovery-service.ts:99-128, 179-194`; Task 5B). Changing the text is governed copy, so this goes to Copy proposals in a later PR. | `app/judges-demo/page.tsx:95-101` |
| UH-5 | Usability hypothesis / privacy-adjacent | A Show Mode visitor's display name is the email-label prefix (`lib/show-mode.ts:43-44`). In shared DEMO26 it is visible to every other visitor. A visitor who types a real address publishes its local part. The sign-in copy says the label is unverified, but not that the prefix becomes a public name. | `lib/show-mode.ts:43-44`, `app/components/attendee-login.tsx:48-51` |
| UH-6 | Usability hypothesis | A visitor's availability is set once at first join, for 15 minutes (`show-mode.ts:56`). Re-entry does not refresh it (`ON CONFLICT DO NOTHING`), so a returning visitor silently drops out of other visitors' For-you list. | `lib/show-mode.ts:46-58` |
| PLV-1 | Product-law deviation, owner-approved | Show Mode uses Supabase Anonymous Auth with an unverified email label, which departs from AGENTS.md Law 5 (email-code accounts). The owner ordered this exception on 2026-11-14 and it is recorded in `Codex-Task6-PR9-Review.md` ("Recorded deviation"). It is reported, not re-litigated. | `lib/http.ts:78-138`, `app/components/attendee-login.tsx` |
| — | Inventory | `.env.example` omits test-only variables and `ALLOW_DEMO_SEED`. | §6 |
| — | Inventory | Dead CSS custom properties. | `app/globals.css:8-16` |

---

## 15. Discrepancies between the pack and the code (for the Reviewer)

| # | Pack claim | Code | Resolution |
|---|---|---|---|
| D-1 | `prisma/show-seed.sql` is insert-only and `lib/show-seed.ts` refreshes availability. | The two are statement-identical. Both upsert persona availability. The difference is that the TS runs automatically on every Show request, while the SQL is never run by anything. | Code wins (§9). |
| D-2 | Test writes use Show Mode labels (for example `p7-a@test.invalid`) in designated test demo events that are not DEMO26. | Anonymous (Show Mode) sessions are hard-gated to DEMO26: `ShowService.join` rejects any other code (`lib/show-mode.ts:33-34`), and the HTTP gate rejects anonymous access to any event that is not `is_demo && event_code==='DEMO26'` (`lib/http.ts:125-136`). | Code wins. Test-identity provisioning is BLOCKED as specified (product contract §8, Level-3 proposal L3-1). |
| D-3 | `evidence()` has four branches. | It has six why-templates. Branch 5 (unmatched seek/offer pair) is not in the pack. | Code wins. The seed is designed so the four named branches fire, and branch 5 is documented (UH-1). |
| D-4 | Show Mode labels carry display names prefixed "TEST ·". | Show join derives the display name from the label prefix (`show-mode.ts:43-44`), so `p7-a@test.invalid` becomes `p7-a`. A "TEST ·" prefix needs a follow-up `PUT /api/profile` by that identity, which is allowed in DEMO26 only. | Code wins. Recorded as a provisioning step. |
| D-5 | "Create judges demo" provides a test demo event. | It does, but it requires an email-code organiser account (`app/organiser/page.tsx:12-27`, `lib/http.ts:93-124`). The Task 6 review records that hosted email-code sign-in was unusable on 2026-11-14 (email template block). Its current status is unknown. | Owner confirmation required (product contract §8). |

---

## 16. Blocker register

| # | Blocker | Affects | Status | Needed to clear |
|---|---|---|---|---|
| B-1 | Show Mode identities cannot enter test demo events other than DEMO26 (D-2). | P1/P5/P6/P7 hosted tests that write to test events | BLOCKED | Owner decision on L3-1 (option A or B in product contract §8) |
| B-2 | Hosted organiser email-code sign-in has unknown status (D-5). | Creating test demo events via "Create judges demo"; email-identity option A | BLOCKED until the owner returns the result | Owner signs in at `/organiser` on the hosted app and reports success or failure (no codes in evidence) |
| B-3 | Law 2 browser suite `test:connections:browser` and `test:arc:browser` fail on stale selectors (ID-1). | Every later PR's mandatory product-law browser evidence | BLOCKED (mandatory test cannot PASS) | A separately scoped test-fix PR with reasoning (L3-6) |
| B-4 | No hosted test credentials (`TEST_APP_URL`, `TEST_ACCOUNT_TOKEN_A/B`). `hosted.test.mjs` skips. | Hosted integration evidence | NOT RUN (owner-provisioned) | Owner provisions a disposable test configuration, or the pack accepts the preview-journey alternative |
| B-5 | The P0 audit has no Vercel preview of its own. The PR is docs-only, and the engineer has no Vercel access to confirm the preview SHA. | P0 hosted evidence | NOT RUN (not applicable to a documentation-only change) | Reviewer notes any preview Vercel creates automatically |

---

## 17. Level-3 proposals (none implemented)

| # | Proposal | Why Level 3 |
|---|---|---|
| L3-1 | Choose the test-identity mechanism: (A) owner-controlled email-code accounts in owner-created judges-demo events, or (B) a scoped change that lets anonymous Show sessions join designated test demo events. | Auth and API contract |
| L3-2 | Sandbox: authorise a separately scoped PR, or decline and keep the shared two-window demo (see product contract §9). | New behaviour and API |
| L3-3 | Ruling on `evidence()` branch 5 (UH-1): keep, reword (copy proposal), or remove. | Law 3 copy and behaviour |
| L3-4 | Whether Path B `shared_reason` should align with Path A, and its copy (UH-2, UH-3). | Behaviour and copy |
| L3-5 | Show Mode display-name derivation and a privacy notice (UH-5). | Copy and behaviour |
| L3-6 | A separate PR to update the stale browser suites (ID-1), with reasoning, without weakening any assertion. | Law and security tests |
| L3-7 | Load the 12-attendee demo seed into DEMO26 (P1; table in `docs/Manus-P0-Demo-Seed.md`). | Data change |
| L3-8 | Fix the `prisma/show-seed.sql` header comment (ID-2) and the stale judges-guide sentence (ID-3, copy proposal). | Protected path and copy |

---

## 18. Effort

NOT AVAILABLE. The platform shows no credit figure for this run, so no comparison against the 6% allocation is made.
