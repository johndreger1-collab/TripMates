# CLAUDE.md — Tripmates

Standing instructions for Claude Code in this repository. Read this file, then
`documentation/STATUS.md`, before doing anything else in a session.

## What this is

**Tripmates** (formerly Rugby Trip Companion): a mobile-first app for small
groups who travel together, from rugby weekends with friends to family holidays.
A shared list of places per trip, a map with score-coloured pins, independent
1-4 ratings blended into a score, a nearby view, a route (crawl) builder,
check-ins and a drink tally, and a one-tap "Get me home". Navigation, live
hours, photos and reviews are handed to Google Maps by link. Rugby is the
default trip type; Family and General trip types and events arrive in B12.

The app is being **rebuilt from scratch** on the same framework as the owner's
**Level UP** app: a React PWA on GitHub Pages, a minimal Apps Script JSON API
bound to a new Google Sheet, and all rules in a shared TypeScript package. See
`documentation/ARCHITECTURE.md`. The old Apps Script `HtmlService` app
(`legacy/apps-script/`) stays deployed as the fallback until cutover (B9); do not
change it unless the owner asks.

## Documents (source of truth, in this order)

1. `documentation/STATUS.md` — where things stand right now. Update it at the end of every phase.
2. `documentation/REQUIREMENTS.md` — what the app must do.
3. `documentation/ARCHITECTURE.md` — how it is built: hosting, auth, API contract, data model.
4. `documentation/PHASES.md` — the build plan (B0-B12), one phase at a time, with acceptance checks.
5. `documentation/DECISIONS.md` — why things are the way they are. Add an entry for every new decision.
6. `documentation/SETUP.md` — one-time accounts and tooling (all free).

`docs/` is the **built website** (GitHub Pages), not documentation. Never edit
it by hand except `docs/config.js`.

If a document and the code disagree, say so, and ask before changing either.

## Level UP is the pattern

Level UP's server code is Apps Script project
`1NETzfOezsVhnTepr0v-PIy1KYQ24GPFVBlYGtZ_lBjYxN4sd96ZEky7P` (read it with
`clasp clone` into the scratchpad, never into this repo, and never push to it).
Its built site is the public `johndreger1-collab/Level_UP` repo. When unsure how
to do something, look at how Level UP does it and follow it; record each
convention you adopt in `documentation/DECISIONS.md`. Never copy Level UP's
secrets, IDs or data.

## Hard constraints

- **Free only.** No paid service, no API that needs a billing account or card, no
  Google Maps Platform keys (Maps JS, Places, Routes). If something seems to need
  one, stop and propose a free alternative.
- **Scale:** 2 users now, 10 at most. No database server, no backend framework,
  no state-management library beyond React's own (context + reducer).
- **Minimal server.** Apps Script does identity, access, validation and storage
  only. Every rule and calculation lives in `packages/domain` and is shared by
  the server and the app. A new action is a short handler: check the caller,
  check membership/ownership, validate with the domain package, lock, write.
- **The client never names a table** and never sends identity. Every action is
  in the allow-list in `apps-script/src/Api.ts`.
- **Data stays in Google Sheets**, reached only through `apps-script/src/Data.ts`.
  The web client never touches the Sheet.
- **Every server write** holds `LockService.getDocumentLock()` in try/finally and
  carries a `requestId` (a replay writes nothing).
- **Ratings and check-ins are append-only; desire-to-try is one row per person
  per place.** Two people must never overwrite each other. Routes use the
  `baseUpdatedAt` stale check.
- **Every API action** verifies the caller (Google ID token or the server's own
  signed session) and checks trip membership or ownership before touching data.
  Never trust an email, user id, trip role or table name sent by the client.
- **No secrets in the repo.** The OAuth client ID and the `/exec` URL are public
  and live in `docs/config.js` (source: `web/public/config.js`). Secrets
  (`SESSION_SECRET`) and the spreadsheet ids go in Script Properties only.

## UI rules

- Tap targets at least 48 px, one-handed use, readable in a dim pub and in sun glare.
- Never colour alone: every pin and badge shows its number or letter.
- Every estimate (distance, walking time) is shown with `~`.
- Visible errors (toast) and visible loading states. A server call takes 1-3 s.
- All Leaflet code stays behind `web/src/map/` (the `TripMap` API), so the map
  library can be swapped.

## How to work a phase

When the owner says "Do Phase Bn":

1. Read `documentation/STATUS.md` and the phase in `documentation/PHASES.md`.
2. Before writing code, list the files you will create or change and every
   assumption. Ask about anything ambiguous. Wait for a go-ahead if the owner is
   present.
3. Build only that phase. If something seems missing, list it at the end instead
   of building it.
4. Run every automated check (`npm run lint`, `npm run typecheck`, `npm test`,
   `npm run build`). Say which `Tests_*` suites the owner must run in the editor.
5. Give the owner manual test steps for **two phones** (iPhone Safari and Android
   Chrome, browser and installed), plus any quota or cost note.
6. Update `documentation/STATUS.md` (and `DECISIONS.md` if anything was decided).
7. Commit on the session's working branch and open a PR to `main`. Do not push
   to `main` directly. Ask before every `clasp push` and never run
   `clasp deploy` without asking.

## Commands

```bash
npm install              # all workspaces
npm run lint             # ESLint
npm run typecheck        # tsc --noEmit, every workspace
npm test                 # Vitest (domain, web) + server tests with test doubles
npm run build            # build:backend + build:web
npm run build:web        # React app -> docs/ (what GitHub Pages serves)
npm run build:backend    # apps-script/src + packages/domain -> apps-script/dist/Tripmates.gs
npm run dev -w web       # local dev server (http://localhost:5173)

# server (ask first)
cd apps-script/dist && npx @google/clasp push
# then, in the sheet: Tripmates menu -> Check installation; Deploy -> Manage deployments -> New version
```

## Things that have bitten this project before

- Text starting with `= + - @` becomes a formula in Sheets. Store it with the
  `sheetSafe` helper and format text columns `@`.
- Dates in Sheets cells turn into `Date` objects; JSON from `doPost` cannot carry
  them. Store and return ISO strings.
- Google Maps short links (`maps.app.goo.gl`) usually carry no coordinates. Keep
  the link for "View in Google Maps" and ask for a pin another way.
- Google Maps hand-off keeps 9 waypoints (11 points) on iPhone. Split routes at
  `MaxWaypoints` (default 9).
- Apps Script web apps cannot answer a CORS preflight. POST with
  `Content-Type: text/plain;charset=utf-8` and `redirect: 'follow'`.
- A new Apps Script deployment version is needed before phones see server
  changes. GitHub Pages can take a minute or two to publish.
- Editor test suites must never depend on or change real Settings, Criteria or
  Library rows (old defect 12): use `ZZTEST` data and clean it up.
- A paste or merge that duplicates code (old defects 2-5) breaks silently in
  Apps Script's shared global scope. The build's install manifest and "Check
  installation" catch it; run it after every push.
