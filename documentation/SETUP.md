# One-time setup (all free)

Some of this already exists for Level UP; the notes say what can be reused.

## 1. GitHub repository and Pages

1. The repo `johndreger1-collab/TripMates` is public (GitHub Pages on the free
   plan needs a public repo; nothing secret is in it).
2. Settings → Pages → Build and deployment → Source: **Deploy from a branch**,
   Branch: **main**, folder **/docs**. (The built site is committed to `docs/`,
   as Level UP does.) The site is
   `https://johndreger1-collab.github.io/TripMates/` (the path is case-sensitive).

## 2. Google Cloud OAuth client (sign-in)

You can add a second OAuth client to Level UP's Google Cloud project or create
a new project; both are free and need no billing account.

1. Google Cloud console → APIs & Services → OAuth consent screen: External,
   app name "Tripmates", your email. While in testing mode, add **every Google
   account that will use the app** as a test user.
2. Credentials → Create credentials → OAuth client ID → **Web application**.
3. Authorised JavaScript origins: `https://johndreger1-collab.github.io` and
   `http://localhost:5173`.
4. The client ID (ends in `.apps.googleusercontent.com`) goes in
   `web/public/config.js` (and so `docs/config.js`) and in the Script Property
   `GOOGLE_CLIENT_ID`. It is public by design.

## 3. clasp (Apps Script from the terminal)

1. `https://script.google.com/home/usersettings` → **Google Apps Script API: On**
   (done in R0).
2. Claude Code runs `npx @google/clasp login --no-localhost` in its container;
   you open the link, approve, and paste back the `localhost` address you land
   on. The login file stays in the container and is never committed. Revoke it
   any time at myaccount.google.com/permissions.

## 4. The new spreadsheet and API (phase B2)

1. Claude Code runs (with your OK) `clasp create --type sheets --title "Tripmates"`
   in `apps-script/dist`: a new spreadsheet in your Drive with its own bound
   script. Its spreadsheet URL and id stay out of the repo.
2. In the script editor → Project Settings → Script properties, add:
   - `GOOGLE_CLIENT_ID`: the client ID from §2
   - `SESSION_SECRET`: 40+ random characters (Claude Code can generate one for
     you to paste; never commit or share it)
   - `OWNER_EMAIL`: your Google email
   - `OLD_SHEET_ID`: the old Tripmates spreadsheet's id (only for the one-off
     place copy; delete it afterwards)
3. Open the spreadsheet → **Tripmates** menu → *Initialize missing schema
   safely*, then *Check installation*, then *Copy places from the old sheet*.
   Approve the permissions Google asks for (spreadsheets, external requests for
   the token check, Maps).
4. Deploy → New deployment → Web app → Execute as **Me**, Who has access
   **Anyone**. Copy the `/exec` URL into `web/public/config.js` / `docs/config.js`.
   For every later server change: `clasp push`, *Check installation*, then
   Deploy → Manage deployments → edit → **New version**. The URL stays the same.

The old app's spreadsheet and deployment are not changed by any of this.

## 5. After cutover (B9)

The new spreadsheet is shared with nobody. People are managed in the app
(Members per trip; Users is filled automatically when you add someone). After
the March trip, archive the old app's deployment and stop sharing the old sheet.

## 6. Two-phone test kit

- iPhone (Safari) and Android (Chrome), each signed in to a Google account that
  is a test user on the OAuth consent screen.
- Test once in the browser and once installed to the home screen.
- Location permission allowed for the Pages site.
