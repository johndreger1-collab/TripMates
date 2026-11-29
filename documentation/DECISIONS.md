# Decision log

Newest at the bottom. One entry per decision: what, why, consequences.

---

**D1. Free only (spec v2, Oct 2026).** No Google Maps Platform APIs or keys.
Map is Leaflet + OpenStreetMap; geocoding and walking times use the Apps Script
`Maps` service; navigation, hours, photos and reviews via Google Maps links.
*Consequence:* hours are a manual note; walking times are straight-line estimates.

**D2. Data access only through `Data.gs`.** Internal functions take the
caller's email as a parameter (`getPlaces_(email, tripId)`); public wrappers
supply it. *Consequence:* tests can act as several people, and the API rewrite
only has to replace the wrappers.

**D3. Append-only ratings and check-ins; whole-route rewrite with a stale check.**
*Consequence:* two people never overwrite each other; undo is a new -1 row.

**D4. Desire to try on the add-place screen and the place card, not the rating screen** (owner, Phase 2).

**D5. Lodging, ground and stations are Anchor places with AnchorKind** (Phase 2).
Supports several lodgings and multi-city trips. Trip lodging/venue columns kept
for compatibility; trip venue still counts as a ground.

**D6. Places have a City; one trip can cover several cities** (Phase 2).

**D7. `MaxWaypoints = 9`** from spike S4 (iPhone kept 9 waypoints, 11 points).

**D8. Google Maps short links are not resolved to a pin** (spike S8). The link
is kept for View in Google Maps; the user places the pin another way.

**D9. Ratings default to "update my last rating" if it is under 12 hours old** (Phase 3).

**D10. *(Superseded by D22.)* Move to the Level UP framework (Nov 2026).** Static PWA on GitHub Pages +
Apps Script JSON API + Google Sheets, built with Claude Code from a GitHub repo.
*Why:* one way of working across projects; version control and PRs; a real PWA
(home-screen app, offline later); the Sheet no longer needs sharing with members;
an action allow-list replaces "every global function is callable".
*Cost:* a rewrite of the client (nine vanilla-JS HTML files), new sign-in setup,
a second deployment during migration. The server data layer is reused almost
unchanged.

**D11. Sign-in with Google ID token verified server-side, then a session token**
(mirrors Level UP: `startSession`, `sessionToken`, `requestId`, `{ok,data|error}`).
Deployment runs as the owner ("Execute as: Me", "Anyone").

**D12. Writes are idempotent by `requestId`** (10-minute reply cache). Needed for
retries and the R10 offline queue.

**D13. *(Superseded by D22: rebuild phases use the prefix B.)* Rewrite phases use the prefix R** (R0-R11) so they do not collide with the
original Phases 0-7.

**D14. Route "Mark visited" also marks the place Been** (owner, Nov 2026).
Marking a stop visited records an ARRIVE check-in for that place (with the
phone's position if known), so the place card and pin show Been. Undoing
"visited" only clears the route flag; the ARRIVE stays, because check-ins are
append-only. If the place is already Been, no extra check-in is added.

**D15. *(Updated by D23.)* This app has its own GitHub repo; Level UP is a style reference only.**
Claude Code copies Level UP's conventions if it can read Level UP's source;
otherwise it uses the defaults in ARCHITECTURE.md.

**D16. The app is renamed Tripmates** (owner, Nov 2026) and widened from rugby
trips to family and general travel. Repo name `tripmates`. Rugby stays the
default trip type, so nothing changes for existing trips.

**D17. Trip types select criteria by a `TripTypes` column on each Criteria row**
(blank = every type) rather than separate copies per type. *Why:* shared rows
(value, service, ambiance) stay single and editable once; scores are stored by
key, so changing a trip's type never breaks old ratings. Family trips hide the
drink tally and food nudge by default (`Trips.ShowTally` overrides).

**D18. Match-day mode becomes event-day mode with an Events tab** (several
events per trip). Old column and setting names (`KickoffISO`, `Fixture`,
`MatchDayTags`, `MatchDayWindow…`) are kept and relabelled; a trip with no
Events rows treats its kickoff as one Match event, so no data migration is
needed. Built in R12, after cutover, so it cannot put the March trip at risk.

---

*Add entries below as Phase R0 records Level UP's conventions (language, folder
layout, lint, tests, service worker, deploy).*

**D19. *(Applies to `legacy/apps-script/` only; D24 for the rebuild.)* R0 tooling: clasp 3, plain JavaScript, `.js` files, docs' default layout**
(Nov 2026). Level UP's source was not available, so the defaults in
ARCHITECTURE.md stand (D15). `clasp` 3.4.1, run with `npx @google/clasp`, no
global install. clasp 3 saves server files as `.js`; the Apps Script editor
still shows them as `.gs`, so `Data.gs` in the docs is `apps-script/Data.js`
on disk. Server code stays plain JavaScript (V8), not TypeScript. The live
project's manifest is unchanged (`executeAs: USER_ACCESSING`) until R2.
*Why:* clasp's default extension needs no config, and a byte-for-byte baseline
keeps the first diff honest.

**D20. Route "Suggest order" already exists** (found in R0). Phase 7 built a
nearest-neighbour + 2-opt reorder in `Route.html` (straight-line distances,
visited stops stay put, nothing changes until Apply). R11's "route
auto-optimisation" therefore means porting it, not designing it.

**D21. Edit trip is added to the old app now, not left for R8** (owner, 11 Nov
2026). The owner wants to set the fixture and kickoff on the existing trip
before March. `updateTrip_` (owner only, script lock, only the fields sent are
changed, blank clears an optional field) changes City, StartDate, EndDate,
Fixture and KickoffISO. Venue and lodging stay with Anchor places, as now.
The kickoff is entered in the phone's own time zone and stored as UTC ISO.
`tripStamp_` now includes those five fields and `getSync` returns `trip` when
the stamp changes, so the other phones see an edit within one poll. R8 ports
the same rules to the API action `updateTrip`.

---

## Rebuild (Nov 2026)

**D22. Rebuild from scratch on Level UP's framework instead of migrating the old
code** (owner, 29 Nov 2026). New code, new spreadsheet, a minimal Apps Script
server. The old app (fixed and phone-tested in R0) stays deployed as the
fallback; if the rebuild has not passed B9 by 15 February 2027, the March trip
uses the old app. Phases are renamed B0-B12. *Why:* the owner wants the two apps
built the same way, and the old code mixes UI, rules and storage in Apps Script.

**D23. Level UP is the pattern, read from its Apps Script project.** Its server
(`clasp clone` of project 1NETz…EZky7P, read-only, into the scratchpad) and its
built site (public `Level_UP` repo) showed the conventions below. The TypeScript
sources themselves are not available; the generated file names them
(`src/*.ts`, `packages/domain/src/*.ts`, `scripts/build-backend.mjs`).

**D24. Conventions copied from Level UP:**
- TypeScript everywhere; an npm workspace with a shared pure-rules package
  (`packages/domain`, Level UP's `@…/domain`), the server in `apps-script/src`,
  and a React + Vite app in `web/`. ESLint; Vitest.
- `scripts/build-backend.mjs` compiles the server and the domain package into
  **one** generated `.gs` file with a build id and an install manifest, plus a
  *Check installation* menu item.
- The server is **bound** to its spreadsheet, runs as the owner, access Anyone;
  a Tripmates menu with *Initialize missing schema safely* (only ever adds).
- `doPost` contract: `{action, idToken | sessionToken, requestId, payload}` as
  `text/plain`; reply `{ok, data | error:{code, message}, serverMs}`; strict
  parsing (unknown keys and identity fields refused); fixed client messages;
  action allow-list; `doGet` is a data-free health check.
- Google ID token checked with tokeninfo (cached 5 min by token hash), then the
  server's own HMAC-SHA256 session token (`SESSION_SECRET`, 14 days, revocable),
  kept by the app in `localStorage`; role and status re-read every request.
- A `Users` tab with invited/active/suspended status and first-sign-in binding
  to the Google account id; `OWNER_EMAIL` Script Property.
- Document lock for writes; per-request memo of sheet reads; `requestId` replay
  memory (6 h); rate limits; `ChangeAudit` tab; snake_case columns.
- Web: `config.js` with `GOOGLE_CLIENT_ID` and `API_URL` editable in the built
  site; Level UP's network-first service worker (never caches sign-in or the
  API); manifest and icons; a `test/` diagnostics page; built site published
  from `docs/`, documentation in `documentation/`.

**D25. Deliberate differences from Level UP.** Server code is uploaded with
`clasp push` from `apps-script/dist` instead of pasted by hand (same result, and
Claude Code can do it with the owner's approval). GitHub Pages serves `main`
`/docs` from this repo rather than a separate site repo. Members per trip sit on
top of Users (Level UP's rows are per person; Tripmates rows are per trip).

**D26. Minimal server = small named actions, not a generic table API** (owner
chose a "thin data API"; refined 29 Nov 2026). A generic read/append/update API
would let the client name tables, which Level UP forbids. Instead each action is
a few lines (identity, membership, domain validation, lock, write) and every
calculation runs in the shared domain package in the browser. The server
computes only what must not be trusted from the client: the stored person score.

**D27. New spreadsheet; only places are copied** (owner, 29 Nov 2026). Old
Places and Seed rows are copied once into a **Library** tab (de-duplicated by
name + city, coordinates and confirmation kept) by an editor-only function that
reads the old sheet; trips pull places from the Library. Old trips, members,
ratings, check-ins and routes are not copied; they stay readable in the old
sheet. The old sheet is never written.

**D28. Desire to try gets its own tab** (one row per person per place) instead
of a JSON cell on Places, so two people never overwrite each other and the rule
"each person changes only their own value" is enforced by row ownership.

**D29. Routes split into Routes + RouteStops**, with the stale check on
`Routes.updated_at`. Matches Level UP's parent/child tables and keeps one
`updated_at` per route.

**D30. New names in the new sheet.** Columns are snake_case; `MatchDayTags`
becomes `event_tags` and `KickoffISO` becomes `kickoff_at` (no compatibility
burden in a new sheet). The app still says "Match day" and "Kickoff" for rugby
trips; B12 adds other event kinds.

