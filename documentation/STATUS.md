# Status — Tripmates (formerly Rugby Trip Companion)

*Last updated: 29 November 2026: rebuild planned (B0 docs). Update this file at
the end of every phase.*

## One-line summary

**Rebuild decided (D22).** Tripmates is being rebuilt from scratch on Level UP's
framework: React PWA on GitHub Pages, a minimal Apps Script API bound to a new
spreadsheet, and shared TypeScript rules (ARCHITECTURE v4, PHASES B0-B12). Only
places are copied from the old sheet (D27).

The **old app** is feature-complete through Phase 7 plus R0 (defects fixed,
Edit trip added), phone-tested, deployed, and is the **fallback for the
early-March 2027 trip**. Its code is now in `legacy/apps-script/` (moved
unchanged; push it from there). R1 (the migration spike) was not started; its
tests move to B1.

**Next: B0** — owner reviews this documentation PR; then the workspace skeleton.
B1 needs the Google OAuth client ID (SETUP §2).

## Repository

`https://github.com/johndreger1-collab/TripMates` (public, default branch
`main`). GitHub Pages (from `main` `/docs`) will serve it at
`https://johndreger1-collab.github.io/TripMates/`; the path is case-sensitive.

## Where the old app lives (fallback until B9)

One Google spreadsheet in the owner's Drive is both the database and the home of
the code: the Apps Script project is **bound to it** (Extensions → Apps Script).
`clasp clone <Script ID>` in R0 pulls that bound project. The spreadsheet URL is
deliberately not recorded in this public repo.

Manifest: V8, time zone Europe/London, web app `executeAs: USER_ACCESSING`,
`access: ANYONE`.

Files (19; in `legacy/apps-script/` the `.gs` files are saved as `.js`, see D19): `appsscript.json`, `Code.gs`, `Setup.gs`, `Auth.gs`, `Data.gs`,
`Geo.gs`, `Tests.gs`, `Index.html`, `Styles.html`, `Map.html`, `Client.html`,
`AddPlace.html`, `Rate.html`, `Live.html`, `Route.html`, `Home.html`,
`Tools.html`, `Extras.html`, `Phase1Check.html`.

## Phase by phase (original build)

| Phase | What | Code | Tested | Notes |
|---|---|---|---|---|
| 0 | Spike S1-S8 | Retired | Yes, on phones | See results below |
| 1 | Data layer, tabs, Members checks | Done | Yes: editor tests, smoke test, two real accounts | |
| 2 | Map, list, filters, card, add place (3 ways), status | Done | Yes, on phones | |
| 3 | Ratings, Skip, blend, split flag, Mine/Mate/Both | Done | Yes, on phones (owner, Nov 2026) | |
| 4 | Nearby, live sync, check-in, tally, mood | Done | Yes, on phones (owner, Nov 2026) | |
| 5 | Route builder, stale-save retry, legs, rhythm warning | Done | Yes, on phones (owner, Nov 2026). Confirm that S6 (two phones editing one route at once) was part of it | |
| 6 | Get me home (floating button), match day, seed/CSV import, pins to review, members, settings | Done and wired in | Yes, on phones (owner, Nov 2026) | The `?page=phase1` member workaround has gone from the Trip tab |
| 7 | Google Maps search shortcuts (`Extras.html`, `#find`), trip recap (`getTripRecap`), food nudge + wind-down (`Live.html`, `#nudgebar`, `PacingEnabled`), exact walking times for route legs (`getExactWalkingTimes`, `Maps.newDirectionFinder`), route "Suggest order" (nearest neighbour + 2-opt, `Route.html`) | Done | Yes, on phones (owner, Nov 2026), except "Suggest order" (not phone-tested; owner wants it kept) | Styles fixed in R0 (defect 1) |

Not built: offline use, editing a trip after
creation (`updateTrip`).

### Phase 0 spike results (recorded)

- **S1 location:** pass on iPhone Safari. Android not tested.
- **S2 identity:** pass for both accounts (second account confirmed in Phase 1).
- **S3 Leaflet map:** pass.
- **S4 directions link:** pass. Google Maps keeps 9 waypoints (11 points); split at 9.
- **S5 geocoding and walking time:** pass, 5/5 pins right; straight-line estimates run about 11% low.
- **S6 two phones writing at once:** deferred to Phase 5; covered by the owner's Phase 5 phone tests (to confirm).
- **S7 polling:** pass; a remote write was seen in about 7 s.
- **S8 links:** view and search-nearby pass; full-link resolve passes; short links fail by design.

## Decisions already made (details in DECISIONS.md)

- v2 spec: free only. Leaflet + OpenStreetMap, no Google Maps Platform APIs.
- "Desire to try" (1-4) is set on the add-place screen and the place card, not the rating screen.
- Ratings are append-only; "Update my last rating" reuses the last VisitTimestamp.
- Lodging, the ground and stations are `Anchor` places with an `AnchorKind`.
- One trip can span several cities (`Places.City`).
- `MaxWaypoints=9`.
- Google Maps short links are kept for "View in Google Maps" but not resolved to a pin.
- The food nudge is per phone: each person's own tally since their last food entry.
- Renamed **Tripmates**; adding Family / General trip types and event-day mode in B12 (D16-D18).
- Route "Mark visited" also marks the place Been (D14).

## Defects found in the live scripts (11 Nov 2026)

All small. Re-checked against the cloned code in R0: every item below is
confirmed. **1-5, 8, 10 and 11 are fixed in R0** (in git; live once the owner runs
`clasp push`). 6, 7 and 9 carry into the rewrite; 12 is about the tests.

1. *(Fixed in R0.)* **Phase 7 styles are placeholders.** `Styles.html` contains literally
   `.nudgebar { ... }`, `.nudgebar .btn-row { ... }` and `.homefab.wind { ... }`
   (probably pasted from a chat summary). The food-nudge banner and the
   wind-down Get me home highlight are therefore unstyled.
2. *(Fixed in R0.)* **Duplicate element IDs in `Index.html`:** `#matchbar` (twice), `#btn-home`
   (twice), and `#home`, `#pinfix`, `#settings` (twice each). The code only finds
   the first of each, so it works, but delete the second copies.
3. *(Fixed in R0.)* **`Styles.html` has a stray second `</style>`** and a repeated
   `.appbar .btn` rule. Harmless.
4. *(Fixed in R0.)* **`Auth.gs` holds two copies of itself** (joined at `}/**`). The second copy
   wins, and it is the complete one (it has `requireAnyTrip_`). Delete the first.
5. *(Fixed in R0; the three copies were identical.)* **`Tests.gs` has the Phase 5 test block three times** (`runPhase5Tests`,
   `runPhase5PublicSmokeTest` and their helpers). The last copy wins. Delete two.
6. **Every global function is callable from the browser**, including test and
   demo functions (`runPhase6Tests` temporarily edits Settings; `createDemoTrip`).
   Quick fix in the old app: delete `Tests.gs` from the deployed project before a
   trip. The rewrite fixes it properly with an action allow-list.
7. **Members can open and edit the Sheet directly** (a consequence of
   "Execute as: User accessing"). The rewrite fixes this.
8. *(Fixed in the old app in R0, D21.)* **No `updateTrip`.** City, dates,
   fixture and kickoff could not be changed after creation. The trip owner now
   has **Edit trip** on the Trip tab; edits reach other phones through the
   live sync.
9. **Route "Mark visited" does not record an ARRIVE check-in**, so the place does
   not become Been. Owner decided it should (D14); build it in R7.
10. *(Fixed in R0.)* `Code.gs` header comment is out of date (still describes Phase 1).
11. *(Found and fixed in R0.)* **Stray text on the map screen.** `Index.html`
    had the literal text `+ Add place:` just before the "Search Google Maps"
    button, so it showed on the map. The button itself had no position and sat
    under "+ Add place" and "Get me home"; it now sits in the right-hand button
    column, above "+ Add place".
12. **Two editor tests assume a fresh spreadsheet** (found in R0, owner's run of
    11 Nov 2026). `runPhase2Tests` "getTripData returns everything" fails when
    `PacingEnabled` is not the default `false`; `runPhase6Tests` "Edinburgh
    starter list loads once" fails when the Seed tab already holds other
    Edinburgh rows, and **it writes the built-in 29-row list into the real Seed
    tab** (27 rows were added on 11 Nov; the owner is checking them). Neither
    is an app bug. Fix the tests in the rewrite (R2) so they never depend on or
    change real Settings or Seed rows.

Fixed since the 8 October snapshots: Phase 6 is wired in; Get me home is a
floating button; `cleanupTestData_` now deletes `Routes` rows.

## Open items (owner to answer)

1. ~~When is the next trip?~~ **Early March 2027.** Rebuild first; keep the old
   app deployed and working as a fallback until B9 passes.
2. ~~Phone tests for Phases 4-7?~~ **Done** (owner). Confirm S6 was included.
3. Lodging for the March trip (needed for Get me home).
4. Fixture and kickoff time.
5. ~~Should route "Mark visited" also mark the place Been?~~ **Yes** (D14).
6. ~~Level UP source~~ Level UP's Apps Script project was read (D23); its
   TypeScript sources are not available, but the generated file shows the
   structure. Nothing waits on this.
7. The Android phone test is still outstanding for S1 (location); B1 test S13 covers it, unless the
   Phase 4-7 tests covered an Android phone.
8. Google OAuth client ID for Tripmates (SETUP §2), needed for B1.
9. GitHub Pages: Settings → Pages → Deploy from a branch → `main` `/docs` (B0/B1).
10. Approve creating the new spreadsheet with `clasp create` (B2).

## Next phase and schedule

**Next: B0** (documentation approved, then the workspace skeleton).

| By | Phases |
|---|---|
| mid December | B0 skeleton, B1 spike (sign-in, session, API, PWA, polling on both phones) |
| early January | B2 server foundation (new sheet, copy places), B3 web shell and deploy |
| early February | B4 map and list, B5 ratings, B6 live sync, B7 routes, B8 trip tools |
| **15 February** | **B9 cutover and acceptance on two phones** |
| late February | Verify the Library for Edinburgh, load the March trip, freeze changes |

If B9 has not passed by 15 February, use the old app for the trip and finish
afterwards. B10 (offline) is optional before March; B11 and B12 come after.

## History: R0 (old app, complete)

**R0: Repository baseline: complete (14 Nov 2026).**

- `apps-script/` holds the live project (baseline commit as cloned, then
  separate fix commits); the live project matches git after each push.
- Fixed in the old app: defects 1-5, 8 (Edit trip, D21), 10 and 11, plus the
  "Search Google Maps" button position.
- Owner's editor run: every suite, smoke test and live check passes, except
  the two test-assumption failures in defect 12. `runEditTripTests`,
  `runEditTripPublicSmokeTest` and `runPhase4Tests` (after the sync change) pass.
- Owner's phone checks pass: stray text gone, food nudge and wind-down styles,
  Suggest order, map buttons not overlapping, Edit trip with match day showing
  on both phones, and no Edit trip button for a member.
- A new deployment version is live, so the phones run all of the above.
- Still to do: the owner is checking the 27 Edinburgh rows the Phase 6 test
  added to the Seed tab (defect 12).
