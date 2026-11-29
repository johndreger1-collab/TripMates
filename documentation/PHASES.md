# Build Phases — Tripmates rebuild (Level UP framework)

Give Claude Code one phase at a time: **"Do Phase Bn. Follow CLAUDE.md."**
Each phase: list files and assumptions first, build, run checks, give two-phone
test steps, update `documentation/STATUS.md`, open a PR.

History: the original app was built in Phases 0-7; the migration plan R0-R12
was replaced by this rebuild after R0 (DECISIONS D22). Phases here use the
prefix **B** so the three numbering schemes never mix. R0's work (the old app in
git, its defects fixed, Edit trip) stands; the old app is the fallback until B9.

```
B0  Docs + workspace skeleton (lint, typecheck, test, builds, CI)
 │
B1  Spike: sign-in, session, API round trip, PWA, location, map, polling on both phones
 │
B2  Server foundation: new sheet, schema, Users, sessions, API, request memo, copy old places
 │
B3  Web shell: sign-in, trip picker, create/edit trip, members, deploy to Pages
 │
B4  Map, list, place card, add place, library and CSV import, pins to review
B5  Ratings and desire to try
B6  Live sync, nearby, check-ins, tally, mood
B7  Routes
B8  Trip tools: Get me home, event day (match day), settings
 │
B9  Cutover + MVP acceptance on two phones   (target: mid February 2027)
 │
B10 Offline (cached trip data, queued writes)
B11 v1.1 extras: Search in Google Maps, food nudge and wind-down, exact walking times, recap, Suggest order
B12 Trip types (Rugby / Family / General) and events
```

Schedule for the early-March trip: B0-B1 by mid December, B2-B3 by early
January, B4-B8 by early February, **B9 by mid February**, then verify the
library for the trip city and freeze. If B9 has not passed by 15 February, the
old app is used for the trip. B10-B12 come after (B10 before March if time allows).

---

## B0 — Docs and workspace skeleton

**Goal:** the repo has Level UP's shape and every check runs, before any feature.

Build:
- This documentation set (done in the B0 docs PR, approved by the owner first).
- ~~Move the old app to `legacy/apps-script/`~~ (done in the B0 docs PR; files
  unchanged, its `.clasp.json` moved with it, so it can still be pushed).
- Root npm workspace: `packages/domain`, `apps-script`, `web`. TypeScript
  strict, ESLint, Vitest. `scripts/build-backend.mjs` producing
  `apps-script/dist/Tripmates.gs` with a build id and install manifest.
- `web/`: React + Vite + TypeScript "hello" page building into `docs/`, with
  `config.js`, `manifest.webmanifest`, Level UP's `sw.js`, icons.
- `.github/workflows/ci.yml`: lint, typecheck, test, build:backend, build:web.

Done when: `npm run lint && npm run typecheck && npm test && npm run build`
pass locally and in CI; the old app still pushes from `legacy/apps-script/`.

---

## B1 — Spike: the risky parts on real phones

**Goal:** prove sign-in, the API and the PWA before building on them. Spike
code goes in `web/` (a `test/` page, like Level UP's) and a **temporary
standalone** Apps Script project, so the old app and its sheet are never touched.

| # | Test | Pass condition |
|---|---|---|
| S9 | Google sign-in on GitHub Pages, both phones, in the browser **and** installed | ID token received; email shown |
| S10 | `startSession` checks the ID token (Execute as Me, Anyone) | Correct email back; a token for another client ID is refused |
| S11 | Round trip: POST `text/plain` to `/exec` from Pages | Works on both phones; median latency recorded |
| S12 | Session survives closing and reopening the installed app | Still signed in without a Google prompt |
| S13 | Geolocation on Pages, both phones, browser and installed | Coordinates returned (closes the Android S1 item) |
| S14 | Leaflet + OSM tiles from the npm bundle on mobile data | Usable within ~3 s with 30 pins |
| S15 | Polling every 20 s for 10 minutes on both phones | Each sees the other's check-in within ~30 s; no auth errors |

Done when: S9-S15 recorded in STATUS. If S9, S12 or S13 fail in the installed
app on iPhone, record the workaround (e.g. use in Safari) before B3.

---

## B2 — Server foundation

**Goal:** the new spreadsheet and API exist, with identity and access enforced,
and the old places are copied in.

Build:
- `clasp create --type sheets --title "Tripmates"` (owner-approved): the new
  spreadsheet with its bound script. Script Properties `GOOGLE_CLIENT_ID`,
  `SESSION_SECRET`, `OWNER_EMAIL`, `OLD_SHEET_ID`.
- `Setup.ts`: schema (ARCHITECTURE §8), "Initialize missing schema safely",
  "Check installation", Tripmates menu, default Criteria and Settings rows,
  invite-first-users helper.
- `Api.ts`, `Auth.ts`, `Session.ts`, `Config.ts`, `Data.ts`, `RequestMemo.ts`:
  strict parsing, allow-list, error envelope, tokeninfo check, Users binding,
  HMAC sessions, document lock, `requestId` replay, audit, rate limits.
- `Trips.ts`, `Places.ts`, `Library.ts`: `getMyTrips`, `createTrip`,
  `updateTrip`, `getTripData`, `getSync`, `addMember`, `removeMember`,
  `savePlace`, `listLibraryCities`, `importFromLibrary`, `importCsv`;
  `Geo.ts`: `geocode`, `resolveMapsLink`.
- `CopyOldPlaces.ts`: editor-only copy of old Places and Seed rows into Library.
- `packages/domain`: access rules, validation, session claims, CSV, status,
  score and blend (needed by `getTripData` consumers and `saveRating` later).
- Tests: Node tests with test doubles for every action (unknown action, missing,
  expired and forged sessions, unregistered and suspended users, member vs
  outsider for every trip action, owner-only actions, `requestId` replay writes
  once, formula-like text); `Tests_*` editor suites.

Done when: all automated tests pass; the owner runs the editor suites and the
copy (Library holds every old place once); `curl`-style calls from the B1 test
page get `getMyTrips` and `getTripData` with a real session.

---

## B3 — Web shell and deploy

Sign-in (Level UP flow: Google button → `startSession` → stored session →
silent renewal on `AUTH_REQUIRED`), trip picker (opens the only trip directly),
create trip, Edit trip (owner), members (owner adds and removes by email), sign
out and sign out everywhere, bottom tabs Map | List | Route | Trip with empty
screens, toasts and loading bar, install prompt. Published to Pages from `docs/`.

Done when: both phones sign in, install the app, create a trip, add the other
person, and see the same trip.

---

## B4 — Map, list, place card, add place

Leaflet map behind `src/map/` with score-coloured numbered pins and square
anchor pins; category chips; city picker; list with sort; place card (bottom
sheet) with Go and View in Google Maps; add place by search (+ drag to
confirm), by tapping the map, by pasting a Google Maps link; anchors (lodging,
ground, station); add from the Library (starter lists and copied places), CSV
import, pins to review.

Done when: REQUIREMENTS §13 items on adding places, pins and the card pass on
both phones.

## B5 — Ratings and desire to try

Rate screen from the Criteria tab (1-4 + Skip), live score, would return, pint
price, notes, update-last vs new visit; desire to try on add and on the card;
blended score, split flag, Mine / Mate's / Both. Server computes and stores the
person score.

## B6 — Live sync, nearby, check-ins, tally, mood

`getSync` loop (pause when hidden), Nearby chip with ~5/~10/~15 min radius,
Locate me, check in (nearest first) and leave, Mark Been (two taps) and Skip,
tally buttons with undo, mood, the group card, recent activity.

## B7 — Routes

Several named routes; add, reorder, remove, mark visited (also an ARRIVE
check-in, D14); ~walk per leg and total; rhythm warning; dashed line map with
numbered pins; Google Maps hand-off split at `MaxWaypoints`; delete (two taps);
`baseUpdatedAt` stale check with automatic retry of the user's change.

Done when: two phones editing one route at once lose nothing (S6).

## B8 — Trip tools

Get me home (floating button, nearest lodging, walk and transit links, nearest
station); event day (match day) from the trip's fixture and kickoff, with
countdown banner, Near the ground, Easy to get in and highlighted tags;
Settings screen (app owner).

## B9 — Cutover and MVP acceptance

REQUIREMENTS §13 on two phones, browser and installed. Then: load the March
trip from the Library, verify pins, stop using the old app, keep it deployed
(read-only by habit) until after the trip, then archive it.

## B10 — Offline

ARCHITECTURE §10. Done when: airplane mode → log two pints and a check-in →
back online → both phones show exactly one of each.

## B11 — v1.1 extras

The old app's Phase 7 features, rebuilt: Search in Google Maps shortcuts; food
nudge and wind-down (`PacingEnabled`); exact walking times (`getWalkingTimes`);
trip recap; route Suggest order (nearest neighbour + 2-opt, D20). One PR each.

## B12 — Trip types and events

REQUIREMENTS §4.6 and §8: `trip_type` and `show_tally` on Trips, `trip_types`
on Criteria, the Events tab, event-day logic over several events, Family
defaults. Done when: REQUIREMENTS §13.1 passes on two phones, and a Rugby trip
with one kickoff behaves exactly as before.
