# Architecture — Tripmates (v4, rebuild)

How the rebuilt Tripmates is put together. It follows **Level UP**, the owner's
other app on the same framework (read from Level UP's Apps Script project and
its built site in Nov 2026; see DECISIONS D22-D30). Everything here is free to
build and run.

The old app (Apps Script `HtmlService`, Phases 0-7 + R0) stays deployed,
unchanged, as the fallback until cutover (phase B9). Its code is kept in
`legacy/apps-script/`.

## 1. Big picture

```
Phone browser / installed PWA  (GitHub Pages, HTTPS, built into docs/)
  ├─ React app: index.html, assets/, sw.js, manifest, config.js
  ├─ Google Identity Services sign-in  -> Google ID token -> startSession -> session token
  ├─ Leaflet + OpenStreetMap tiles (display only, behind src/map/)
  ├─ @tripmates/domain: every rule (scores, blend, walking, legs, rhythm, tally, event day, validation)
  └─ fetch POST text/plain {action, sessionToken, requestId, payload} ─────┐
                                                                          ▼
Apps Script web app, BOUND to the new Tripmates spreadsheet               doPost(e)
(Execute as: Me, Who has access: Anyone)
  ├─ Api       strict parsing, action allow-list, error envelope
  ├─ Auth      Google ID token check (tokeninfo), Users tab, first sign-in binding
  ├─ Session   HMAC-signed session tokens (SESSION_SECRET), 14 days
  ├─ Data      the only code that touches the Sheet: records, document lock, request memo
  ├─ <feature> one small file per feature: check access, validate (domain), lock, write
  ├─ Geo       Maps.newGeocoder(), Maps.newDirectionFinder(), Google Maps link reading
  └─ Setup     schema, "Initialize missing schema safely", install check, menu
                                                                          ▼
Google Sheet "Tripmates" (owner's Drive only; shared with nobody)
```

Navigation, live opening hours, photos and reviews: links that open Google Maps.

**Minimal server, shared rules.** The server's job is identity, access,
validation and storage. Each action is a short handler: who is calling, may they
touch this trip, is the input valid (using the same `@tripmates/domain`
functions the app uses), then one locked write. All calculation (scores, blends,
status, walking estimates, legs, rhythm, tally, event-day windows, recap) lives
in `@tripmates/domain`, runs in the browser, and is unit-tested once. The server
only calculates what it must not trust the client for: the person score stored
with a rating (computed from the criteria weights at save time).

**The client never names a table** and never sends identity (email, user id,
role). Every action is named and allow-listed.

## 2. Free services used

| Need | Service | Cost note |
|---|---|---|
| Code, history, PRs | GitHub (public repo) | Free. Pages on the free plan needs a public repo; nothing secret is in it. |
| Front-end hosting | GitHub Pages from `main` `/docs` | Free. The built site is committed to `docs/` (Level UP's way). |
| Sign-in | Google Identity Services (OAuth client ID) | Free; no billing account. |
| API | Apps Script web app | Free; daily quotas on the owner's account. |
| Database | Google Sheets | Free. |
| Geocoding, exact walking times | Apps Script `Maps` service | Free, no key, daily quota. |
| Map display | Leaflet + OpenStreetMap tiles | Free for light use; keep attribution; no bulk download. |
| Apps Script from the terminal | `clasp` 3 | Free; needs the Apps Script API on in the owner's settings. |

## 3. Repository layout

Mirrors Level UP (an npm workspace, TypeScript everywhere):

```
TripMates/
├─ CLAUDE.md  README.md
├─ documentation/           STATUS, REQUIREMENTS, ARCHITECTURE, PHASES, DECISIONS, SETUP, KICKOFF_PROMPTS
├─ package.json             workspaces; scripts: lint, typecheck, test, build, build:backend, build:web
├─ eslint.config.js  tsconfig.base.json
├─ packages/domain/         @tripmates/domain: pure rules, no I/O (Vitest)
│  └─ src/                  score.ts blend.ts status.ts walk.ts legs.ts rhythm.ts tally.ts eventDay.ts
│                           validation.ts access.ts session.ts settings.ts tags.ts csv.ts types.ts
├─ apps-script/             the server
│  ├─ src/                  Api.ts Auth.ts Session.ts Config.ts Data.ts RequestMemo.ts Setup.ts Geo.ts
│  │                        Trips.ts Places.ts Ratings.ts CheckIns.ts Routes.ts Library.ts Settings.ts
│  │                        CopyOldPlaces.ts  Tests_*.ts
│  ├─ test/                 Node tests with test doubles for SpreadsheetApp, LockService, CacheService…
│  ├─ appsscript.json
│  └─ dist/                 GENERATED: Tripmates.gs (one file) + appsscript.json + .clasp.json
├─ scripts/build-backend.mjs  compiles apps-script/src + packages/domain into dist/Tripmates.gs,
│                             with a build id and an install manifest (InstallCheck)
├─ web/                     React + Vite + TypeScript
│  ├─ index.html  vite.config.ts
│  ├─ public/               config.js manifest.webmanifest sw.js icons
│  └─ src/
│     ├─ api/               fetch client, session handling, error codes, retries
│     ├─ auth/              Google sign-in, session start and renewal
│     ├─ map/               the only Leaflet code (TripMap: create, setPins, setRoute, setMe, fit, flyTo)
│     ├─ screens/           Map List Route Trip Rate AddPlace CheckIn Home Settings PinFix EditTrip
│     ├─ components/        Toast, Busy, BottomSheet, Chips, NumPick…
│     └─ state/             trip store (React context + reducer), sync loop
├─ docs/                    GENERATED: the built site GitHub Pages serves (config.js is editable in place)
├─ data/seed/edinburgh.csv
├─ legacy/apps-script/      the old HtmlService app, unchanged, until cutover
└─ .github/workflows/ci.yml lint, typecheck, tests and both builds on every PR
```

`docs/` is build output only. Documentation lives in `documentation/`.

## 4. Request and reply contract

Same envelope as Level UP:

```http
POST {API_URL}                              # the Apps Script /exec URL from config.js
Content-Type: text/plain;charset=utf-8      # a "simple" request: no CORS preflight
redirect: follow
```

```json
{ "action": "getTripData",
  "sessionToken": "…",          // or "idToken" (startSession only)
  "requestId": "uuid",          // 8-64 chars [A-Za-z0-9_-], one per logical request
  "payload": { "tripId": "…" } }
```

Reply (always HTTP 200):

```json
{ "ok": true,  "data": { … }, "serverMs": 412 }
{ "ok": false, "error": { "code": "NOT_MEMBER", "message": "You are not a member of this trip." }, "serverMs": 35 }
```

Parsing is strict: unknown top-level keys, two credentials, a non-object
payload, or identity fields inside the payload (`email`, `userId`, `user_id`,
`role`, `owner`…) are `BAD_REQUEST`. Clients only ever get the fixed message for
a code; `VALIDATION_ERROR` may add `details` keyed by field with fixed,
value-free texts.

Error codes (stable): `AUTH_REQUIRED`, `AUTH_UNAVAILABLE`, `ACCESS_DENIED`
(not registered or suspended), `NOT_MEMBER`, `NOT_OWNER`, `BAD_REQUEST`,
`VALIDATION_ERROR`, `NOT_FOUND`, `STALE` (route saves), `BUSY` (lock timeout),
`QUOTA` (Maps daily limit), `RATE_LIMITED`, `SERVER_ERROR`.

## 5. Sign-in, sessions and who may use the app

1. The app loads Google Identity Services and gets an **ID token**.
2. `startSession` (top-level `idToken`): the server checks it with Google's
   tokeninfo endpoint (cached 5 min by SHA-256 of the token) and requires
   `aud` = Script Property `GOOGLE_CLIENT_ID`, `iss` = Google, `exp` in the
   future, `email_verified` = true, a `sub`. Fails closed.
3. The caller must have a row in **Users** with status `invited` or `active`.
   The first real sign-in activates an invited row and binds it to the Google
   account id (`auth_subject`); later sign-ins must match it.
4. The server returns a **session token** it signed itself (HMAC-SHA256 with
   Script Property `SESSION_SECRET`, 32+ characters; no secret means no
   sessions). It holds only who (email and Google id) and expiry (14 days).
   Role and status are re-read from Users on every request. "Sign out
   everywhere" revokes a person's earlier sessions; rotating the secret signs
   everyone out.
5. On `AUTH_REQUIRED` the app gets a fresh ID token, starts a new session and
   retries once.
6. ID tokens are kept in memory only. The session token is kept in
   `localStorage` so the installed app stays signed in for 14 days (Level UP's
   rule; acceptable because the token is signed, short-lived and revocable).

**Users** decides who may use the app at all (stops strangers spending the
owner's quota). **Members** decides who may see each trip. Adding someone to a
trip by email also adds them to Users as `invited` if they are new. Only the
app owner (`role = owner` in Users, matching Script Property `OWNER_EMAIL`) can
change Settings and Criteria.

## 6. Action allow-list (Api.ts)

| Action | Access | Notes |
|---|---|---|
| `startSession` | valid Google ID token + Users row | returns `{ sessionToken, expiresAt, user }` |
| `whoami` | signed in | |
| `signOutEverywhere` | signed in | revokes the caller's sessions |
| `getMyTrips` | signed in | trips the caller is a member of |
| `createTrip` | signed in | caller becomes the trip owner |
| `updateTrip` | trip owner | city, dates, fixture, kickoff (trip type and tally switch added in B12) |
| `getTripData` | member | trip, members, places, desires, ratings, check-ins (36 h), routes, criteria, settings, stamps |
| `getSync` | member | check-ins since a time; places, ratings, desires, members, trip only when the trip stamp changed; routes when the route stamp changed |
| `addMember` / `removeMember` | trip owner | by email; soft remove |
| `savePlace` | member | create, or update the fields sent |
| `setDesire` | member | the caller's own desire-to-try for one place |
| `saveRating` | member | append-only; server computes the person score |
| `addCheckIn` | member | append-only (ARRIVE, LEAVE, SKIP, drinks, FOOD, UNDO, MOOD) |
| `saveRoute` / `deleteRoute` | member | whole-route write with `baseUpdatedAt` stale check |
| `listLibraryCities` / `importFromLibrary` / `importCsv` | member | the place library (seed lists + copied places) |
| `geocode` / `resolveMapsLink` | member of any trip | cached 6 h; `QUOTA` on the daily limit |
| `getWalkingTimes` | member | exact walking times for route legs (Maps directions), cached 6 h |
| `saveSettings` | app owner | settings and tag lists |

Editor-only (menu items, never actions): initialize schema, check
installation, copy places from the old sheet, invite the first users, test suites.

## 7. Writes: locks, idempotency, audit

- Every write runs inside `LockService.getDocumentLock()` (the script is bound)
  in try/finally; a lock timeout is `BUSY`.
- Every write carries `requestId`. The reply is remembered in `CacheService`
  for 6 hours; the same id again returns the same reply and writes nothing.
- Ratings and check-ins are append-only. Desire-to-try is one row per person per
  place. Routes are rewritten whole, refused with `STALE` if `updated_at` moved.
- Place, trip, member and route changes add a row to `ChangeAudit` (best
  effort; never blocks the write).
- Text starting with `= + - @` is stored safely (`sheetSafe`) and read back
  unchanged; text columns are formatted `@`; times are ISO strings.
- A per-request memo keeps each tab's rows for the length of one request only.

## 8. Data model (new spreadsheet, snake_case)

Header row = column names; the first column is the key. Columns are added only
at the end; "Initialize missing schema safely" only ever adds tabs and columns.
IDs are UUIDs; times are ISO 8601 UTC text.

- **Users:** user_id, email, display_name, role (owner/member), account_status (invited/active/suspended), auth_subject, created_at, updated_at
- **Trips:** trip_id, city, start_date, end_date, fixture, kickoff_at, created_by, created_at, updated_at
- **Members:** member_id, trip_id, user_id, display_name, role (owner/member), added_at, removed_at
- **Places:** place_id, trip_id, name, category, anchor_kind, city, area, address, lat, lng, coord_source, coord_confirmed, google_maps_url, source, local_tags, event_tags, hours_note, notes, last_verified, added_by, created_at, updated_at, deleted_at
- **Desires:** desire_id, trip_id, place_id, user_id, value (1-4 or blank), updated_at
- **Ratings:** rating_id, trip_id, place_id, user_id, visit_at, scores_json, person_score, would_return, pint_price, notes, created_at
- **CheckIns:** check_in_id, trip_id, user_id, place_id, type, value, at, lat, lng
- **Routes:** route_id, trip_id, name, updated_by, updated_at, deleted_at
- **RouteStops:** route_id, stop_order, place_id, planned_arrival, stop_note, visited
- **Criteria:** category, criterion_key, label, weight, active, sort_order, trip_types
- **Settings:** key, value (keys as REQUIREMENTS §5.2)
- **Library:** library_id, city, name, category, anchor_kind, area, address, lat, lng, coord_confirmed, google_maps_url, local_tags, event_tags, hours_note, notes, last_verified, verify_flag, source (seed/old_sheet)
- **ChangeAudit:** audit_id, action, entity_type, entity_id, actor_user_id, request_id, changed_at

Planned later (B12, trip types and events): Trips + trip_type, show_tally;
new **Events** tab (event_id, trip_id, kind, name, start_at, end_at,
venue_place_id, created_by, created_at, updated_at).

Derived, never stored: status (Want/Been/Skipped), blended score, split flag,
drink totals, time since last drink, walking estimates, recap.

**Data from the old app:** only places come across (owner, Nov 2026). The
editor-only `copyPlacesFromOldSheet` reads the old spreadsheet (Script Property
`OLD_SHEET_ID`) and adds every old place and old Seed row to **Library**
(de-duplicated by name + city, keeping coordinates and whether they were
confirmed). Trips then pull places from the Library. The old sheet is only read.

## 9. Live sync

Every `RefreshSeconds` (default 20) the app calls `getSync(tripId, since,
stamp, routeStamp)`. Check-ins since `since` (the app asks for a minute of
overlap; ids de-duplicate) always come back; places, desires, ratings, members
and the trip only when the trip stamp changed; routes only when the route stamp
changed. Polling pauses while the page is hidden and catches up on return.

## 10. Offline (phase B10)

- Service worker (Level UP's): the page and `config.js` network-first with a
  4 s fallback to the saved copy; `assets/` cache-first (hashed names); never
  Google sign-in, never the API.
- IndexedDB keeps the last `getTripData` per trip, so map and list open with no
  signal, read-only, marked "offline, last updated …".
- Check-ins, tally, mood and ratings made offline are queued in IndexedDB with
  their `requestId` and sent in order when back online.

## 11. Build and deploy

- `npm run lint`, `npm run typecheck`, `npm test` (domain, server test doubles,
  web) and both builds run in CI on every PR.
- **Web:** `npm run build:web` writes the site to `docs/`; merging to `main`
  publishes it (Pages source: `main`, `/docs`). `docs/config.js` holds
  `GOOGLE_CLIENT_ID` and `API_URL` and can be edited without a rebuild.
- **Server:** `npm run build:backend` writes `apps-script/dist/Tripmates.gs`;
  `clasp push` from `apps-script/dist` uploads it (Level UP pastes the file by
  hand; clasp does the same job). The owner then runs *Check installation* from
  the sheet's Tripmates menu. A new **version** of the one web-app deployment
  makes phones use it; the deployment id, and so the `/exec` URL, never
  changes. Pushes are asked for; deploys are owner-approved.
- Script Properties: `GOOGLE_CLIENT_ID`, `SESSION_SECRET`, `OWNER_EMAIL`,
  `OLD_SHEET_ID` (only for the one-off copy).

## 12. Testing

- **Domain:** Vitest unit tests for every rule (scores, blend, split, status,
  walk estimate, legs and `MaxWaypoints`, rhythm, tally with undo, event-day
  window, validation, session claims, CSV).
- **Server:** Node tests run the real server code against test doubles for
  `SpreadsheetApp`, `LockService`, `CacheService`, `PropertiesService`,
  `UrlFetchApp` and `Utilities`, so Claude Code can run them. Plus `Tests_*`
  suites run from the editor against the real Sheet (they create and remove
  their own `ZZTEST` rows only, and never touch real Settings, Criteria or
  Library rows).
- **Web:** Vitest + Testing Library for screens with logic; a Playwright smoke
  test of the built site with a stubbed API.
- **Two phones:** every phase ends with an iPhone Safari + Android Chrome script,
  in the browser and installed.
