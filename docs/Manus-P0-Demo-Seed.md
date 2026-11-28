# Manus P0 demo seed proposal

Audited commit: `0b1e225f02f5abbc932ae9984290af3b6ce2ebf9`. Status: **proposal only.** Nothing here has been loaded into any hosted database. The roster is Owner-approved data for P1. Loading it anywhere other than a migrated local PGlite instance is a Level-3 data change (see §6 and §7).

## 1. Constraints applied

- **Fictional data.** All names, roles and organisations are invented. Every organisation carries the suffix "(demo)". No real person or company is intended. The real-company collision check is **NOT RUN**, because no authoritative registry is available in this environment. The Owner should check the organisation names before P1 (Owner decision S-2).
- **Names.** The roster includes Japanese names (Haruka Sato, Kenji Watanabe, Yuki Nakamura) and Chinese names (Wei Zhang, Mei Lin, Jiahao Liu), alongside Nigerian, Indian, Swedish, Spanish-language and English names.
- **No stereotyped pairings.** Roles were assigned independently of name origin. Draft pairings that matched a cultural or gender stereotype were swapped: there is no tech-only cluster for East Asian names and no care-only roles for women. Some examples of the result: a Japanese garden coordinator, a Chinese theatre lighting designer, a Swedish battery engineer, an Indian furniture maker, and a Japanese bicycle mechanic.
- **Schema fields only.** Every field maps to an existing column or API field:
  - `display_name`, `goal`, `role`, `organization`, `industry`, `introduction`;
  - `field` with `field_visible`, shown as expertise;
  - `networking_goals`;
  - `user_interests` of type `interest` / `help` / `learn` / `ask_me_about`, all with `share_consent=true`;
  - `answers`.

  Interest tags come only from the event's allowed `interest_tags`: AI, Finance, Energy, Sustainability, M&A, Technology, Design, Research. Networking goals come only from the allowed set: Find collaborators, Meet investors, Find customers, Learn from experts, Explore opportunities. Goals and answers use the existing question options.
- **Existing personas unchanged.** Rows 1–2, Alex Morgan and Maya Chen, are the existing `lib/show-seed.ts` personas, reproduced as they are. Their copy is not changed here.
- **No photos.** `photo` is left empty, so no image assets are introduced.

## 2. Roster (12 attendees)

| # | Name | Role | Organisation | Industry · expertise | Goal (intention) | Networking goals | Interests (tags) | Offers (help) | Seeks (learn) | Ask me about | Seeded answers (positions 0–4; goal) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Alex Morgan | Product designer | Common Ground (demo) | — | Explore something new | — | — | Product design | Customer research | — | none (Show seed inserts no answers) |
| 2 | Maya Chen | User researcher | Field Notes (demo) | — | Explore something new | — | — | Customer research | Product design | — | none (Show seed inserts no answers) |
| 3 | Haruka Sato | Community garden coordinator | Greenrow Commons (demo) | Food and agriculture · Volunteer programmes | Just socialize | Explore opportunities | Sustainability | Grant writing | Event photography | Seed swaps | Tea; Morning; Out into nature; Try it and see; Reading a book; goal answer: Just socialize |
| 4 | Wei Zhang | Theatre lighting designer | Lamplight Stageworks (demo) | Performing arts · Stage lighting | Explore something new | Find collaborators | Design | Stage lighting | Data visualisation | — | Coffee; Evening; Exploring the city; Try it and see; Watching a film; goal answer: Explore something new |
| 5 | Amara Okafor | Public health nurse | Northgate Health Collective (demo) | Healthcare · Community outreach | Find teammates | Find collaborators | Technology | Clinic scheduling | Data visualisation | Mobile clinics | Tea; Morning; Exploring the city; Make a plan; Reading a book; goal answer: Find teammates |
| 6 | Kenji Watanabe | Secondary-school physics teacher | Riverside Learning Lab (demo) | Education · Lesson design | Find teammates | Learn from experts | Energy | Lesson design | Podcast editing | — | Coffee; Evening; Out into nature; Make a plan; Watching a film; goal answer: Find teammates |
| 7 | Mei Lin | Marine biologist | Tidewater Field Station (demo) | Research · Field sampling | Meet people in my field | Find customers | AI | Field sampling methods | Brand photography | — | Tea; Evening; Out into nature; Try it and see; Watching a film; goal answer: Meet people in my field |
| 8 | Priya Raman | Furniture maker | Birchline Workshop (demo) | Craft and manufacturing · Joinery | Just socialize | Learn from experts, Explore opportunities | Design | Joinery | Online shop setup | — | Tea; Evening; Exploring the city; Make a plan; Reading a book; goal answer: Just socialize |
| 9 | Sofia Lindqvist | Battery recycling engineer | Second Cell Works (demo) | Energy · Process engineering | Find teammates | Meet investors | Energy, Sustainability | Process engineering | Spanish conversation | Battery chemistry | Coffee; Morning; Exploring the city; Try it and see; Reading a book; goal answer: Find teammates |
| 10 | Tomás Herrera | Museum archivist | Harbour City Archive (demo) | Culture and heritage · Archival research | Explore something new | Find customers | Research | Archival research | Audio restoration | — | Tea; Morning; Exploring the city; Try it and see; Reading a book; goal answer: Explore something new |
| 11 | Jiahao Liu | Graphic novel illustrator | Paper Kite Press (demo) | Publishing | Explore something new | Find collaborators | AI | — | Print production | — | Tea; Evening; Out into nature; Try it and see; Watching a film; goal answer: Explore something new |
| 12 | Yuki Nakamura | Bicycle mechanic | Spoke & Sprocket Co-op (demo) | Transport | Just socialize | — | Technology | — | — | — | Coffee; Evening; Exploring the city; Make a plan; Watching a film; goal answer: Just socialize |

The goal options are indexed as follows: Find teammates 0, Meet people in my field 1, Explore something new 2, Just socialize 3. Answer positions 0–4 are Coffee/Tea, Morning/Evening, Out into nature/Exploring the city, Make a plan/Try it and see, and Reading a book/Watching a film. Position 5 is the event-goal question. Each attendee's "Goal (intention)" equals their position-5 answer.

Introductions:

| Attendee | Introduction |
|---|---|
| Alex Morgan | — |
| Maya Chen | — |
| Haruka Sato | I run volunteer days and seed swaps for a neighbourhood garden network. |
| Wei Zhang | I light small-stage productions and touring shows. |
| Amara Okafor | I coordinate community vaccination clinics. |
| Kenji Watanabe | I build hands-on experiments for teenage students. |
| Mei Lin | I study kelp forest recovery along rocky coastlines. |
| Priya Raman | I make chairs from reclaimed timber. |
| Sofia Lindqvist | I design processes for recovering metals from used batteries. |
| Tomás Herrera | I catalogue and digitise letters from the city's port history. |
| Jiahao Liu | I draw long-form comics about everyday life. |
| Yuki Nakamura | I teach weekend repair classes at a community bike shop. |

## 3. Reference viewer fixture

| Field | Value |
|---|---|
| Display name | `TEST · Reference viewer` |
| Role | Attendee |
| Goal (intention) | Meet people in my field |
| Networking goals | Learn from experts |
| Interests | Research, Sustainability |
| Offers (help) | Data visualisation |
| Seeks (learn) | Grant writing |
| Answers | Coffee; Morning; Out into nature; Make a plan; Reading a book; goal answer: Meet people in my field (`[0,0,0,0,0,1]`) |

Branch coverage that the real code produced for this viewer (`lib/discovery.ts:28-57`). The four branches the pack requires all fire:

| `evidence()` branch | Fires for |
|---|---|
| Seek/offer: "You’re looking for X; they offer X." / "You offer X; they’re looking for X." | Haruka Sato (seek); Amara Okafor, Wei Zhang (offer) |
| Shared goal | Kenji Watanabe, Priya Raman (networking goal); Mei Lin (goal line) |
| Shared tag | Sofia Lindqvist (Sustainability), Tomás Herrera (Research) |
| Intentions fallback ("Their goal: …"; fires only when the person has no consented offers) | Jiahao Liu, Yuki Nakamura |
| Branch 5, unmatched seek and offer (not in the pack; audit UH-1 and D-3) | Alex Morgan, Maya Chen |

## 4. Real-code output for the reference viewer

**How it was produced (LOCAL, not hosted; result PASS).** The scratch harness `work/seed-check.mjs` is git-ignored and not part of this PR. It was run with `node --import tsx work/seed-check.mjs` on the audited commit, and it did the following:

1. Applied every migration in `prisma/migrations/` to an in-memory PGlite.
2. Created a judges-demo event through the real `POST /api/events {"demo":true}` handler (`lib/http.ts` → `EntryService.create`) as organiser identity 1.
3. Enrolled each attendee and the viewer through the real `POST events/join`, `PUT profile` and `POST questionnaire` handlers.
4. Checked everyone in through the organiser `POST events/:id/check-in` handler and opened availability.
5. Read `GET discover?tab=for-you` as the viewer.
6. Sent `POST connections` from the viewer to each attendee to capture the stored `shared_reason`.

No text below was written by hand. The cells are copied from the harness output (`work/seed-check.out.json`).

For-you order (the server order; the UI renders no rank): Kenji Watanabe → Priya Raman → Mei Lin → Amara Okafor → Haruka Sato → Wei Zhang → Sofia Lindqvist → Yuki Nakamura → Tomás Herrera → Jiahao Liu → Maya Chen → Alex Morgan

| Attendee | `why` (evidence()) | `topics` | stored `shared_reason` (send()) |
|---|---|---|---|
| Alex Morgan | You’re looking for “Grant writing”; they offer “Product design”. | Product design · Customer research · Explore something new | Meet people in my field · Explore something new |
| Amara Okafor | You offer “Data visualisation”; they’re looking for “Data visualisation”. | Data visualisation · Clinic scheduling · Technology | Morning |
| Haruka Sato | You’re looking for “Grant writing”; they offer “Grant writing”. | Grant writing · Sustainability · Event photography | Morning |
| Jiahao Liu | Their goal: “Explore something new”. | Print production · AI · Explore something new | Out into nature |
| Kenji Watanabe | Shared goal: “Learn from experts”. | Learn from experts · Lesson design · Podcast editing | Coffee |
| Maya Chen | You’re looking for “Grant writing”; they offer “Customer research”. | Customer research · Product design · Explore something new | Meet people in my field · Explore something new |
| Mei Lin | Shared goal: “Meet people in my field”. | Meet people in my field · Field sampling methods · Brand photography | Out into nature |
| Priya Raman | Shared goal: “Learn from experts”. | Learn from experts · Joinery · Online shop setup | Make a plan |
| Sofia Lindqvist | Shared interest: “Sustainability”. | Sustainability · Process engineering · Spanish conversation | Coffee |
| Tomás Herrera | Shared interest: “Research”. | Research · Archival research · Audio restoration | Morning |
| Wei Zhang | You offer “Data visualisation”; they’re looking for “Data visualisation”. | Data visualisation · Stage lighting · Design | Coffee |
| Yuki Nakamura | Their goal: “Just socialize”. | Technology · Just socialize | Coffee |

The Discover payload keys were `available, displayName, expertise, goalLine, goals, industry, introduction, offers, organization, participantId, photo, role, saved, seeks, tags, topics, why`. No score, percentage, rank or count field is present (Law 1).

## 5. Show Mode default viewer (emulation)

Real DEMO26 visitors get a preset profile with no answers (`lib/show-mode.ts:43-70`): role Attendee, goal "Explore something new", help `Ideas`, learn `People`. The harness **emulated** this viewer with a fixture identity carrying the same profile in the same judges-demo event, because the Show route only seeds DEMO26 and cannot load this roster. The why-text paths are the same functions, but this is an emulation and not a DEMO26 run.

For-you order: Jiahao Liu → Tomás Herrera → Wei Zhang → Maya Chen → Alex Morgan → Yuki Nakamura → Sofia Lindqvist → Priya Raman → Mei Lin → Kenji Watanabe → Amara Okafor → Haruka Sato

| Attendee | `why` (evidence()) | `topics` | stored `shared_reason` (send()) |
|---|---|---|---|
| Alex Morgan | Shared goal: “Explore something new”. | Explore something new · Product design · Customer research | You're both here to Explore something new |
| Amara Okafor | You’re looking for “People”; they offer “Clinic scheduling”. | Clinic scheduling · Data visualisation · Technology | Explore something new · Find teammates |
| Haruka Sato | You’re looking for “People”; they offer “Grant writing”. | Grant writing · Event photography · Sustainability | Explore something new · Just socialize |
| Jiahao Liu | Shared goal: “Explore something new”. | Explore something new · Print production · AI | You're both here to Explore something new |
| Kenji Watanabe | You’re looking for “People”; they offer “Lesson design”. | Lesson design · Podcast editing · Energy | Explore something new · Find teammates |
| Maya Chen | Shared goal: “Explore something new”. | Explore something new · Customer research · Product design | You're both here to Explore something new |
| Mei Lin | You’re looking for “People”; they offer “Field sampling methods”. | Field sampling methods · Brand photography · AI | Explore something new · Meet people in my field |
| Priya Raman | You’re looking for “People”; they offer “Joinery”. | Joinery · Online shop setup · Design | Explore something new · Just socialize |
| Sofia Lindqvist | You’re looking for “People”; they offer “Process engineering”. | Process engineering · Spanish conversation · Energy | Explore something new · Find teammates |
| Tomás Herrera | Shared goal: “Explore something new”. | Explore something new · Archival research · Audio restoration | You're both here to Explore something new |
| Wei Zhang | Shared goal: “Explore something new”. | Explore something new · Stage lighting · Data visualisation | You're both here to Explore something new |
| Yuki Nakamura | Their goal: “Just socialize”. | Technology · Just socialize | Explore something new · Just socialize |

Findings:

- Branch 5 ("You’re looking for “People”; they offer …") fires for 6 of the 12 attendees. That is the visible effect of the preset `learn: People` topic (audit UH-1).
- Shared-goal and fallback text is grounded.
- `shared_reason` uses Path A ("You're both here to …") when the goal lines match. Otherwise it falls back to Path B, which joins the two goal lines (audit §12).

## 6. Seed copies and loading

- Today only `lib/show-seed.ts` runs. It runs on every `/api/show/*` request. `prisma/show-seed.sql` is a statement-identical copy that the app never executes (audit §9).
- Adding rows 3–12 to DEMO26 would mean extending both copies in lockstep, because `tests/show-mode.test.mjs:145-153` asserts their identity. It would also need new fixed `de002600-…` user, participant, topic and answer IDs. It changes live demo data, so it is a **Level-3 data change** for P1.
- Personas have no Auth identity. They appear in Discover, but they can never accept, decline or meet, so every invitation to them expires after 15 minutes. With 12 personas, shared-DEMO26 inbox saturation (audit §10) spreads further but does not go away.
- For designated test demo events (judges demo), the roster can only be applied by real accounts filling in the profile and questionnaire, as in the harness. See product contract §8 for the test-identity blocker.

## 7. Owner decisions for this seed

| ID | Decision |
|---|---|
| S-1 | Approve the roster (names, roles, organisations, topics, answers) for P1, or request changes. |
| S-2 | Confirm that no organisation name collides with a real company (the check is NOT RUN here). |
| S-3 | Choose where it is loaded: DEMO26 via both seed copies (Level 3), test events only, or local PGlite tests only. |
| S-4 | Rule on branch 5 copy before P1 evidence relies on it (audit UH-1). |
