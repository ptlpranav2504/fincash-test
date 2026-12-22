# Fincash sharing test (throwaway)

A single web page that checks whether Fincash's plan works: Google sign-in with **only** the
`drive.file` permission, one person creates a Sheet, shares it with another account, and that
account opens and edits it.

The page will live at: **https://ptlpranav2504.github.io/fincash-test/**

Plain HTML and JavaScript. No installs, no build step. Three files:
- `index.html`: the page.
- `config.js`: three public identifiers (`CLIENT_ID`, `API_KEY`, `PROJECT_NUMBER`) that you fill in.
- `README.md`: this file.

The page stores nothing. The sign-in token is kept in memory only and is gone when the tab closes.

---

## Turn on GitHub Pages

That address only works from a **public** repository named **`fincash-test`**. The `fincash`
repository is private, and GitHub Pages on a private repository needs a paid GitHub plan, so
use a separate, free, public repository. The page contains no secrets: everything in
`config.js` is a public identifier.

1. On github.com, click **+** (top right) → **New repository**.
2. Owner: `ptlpranav2504`. Repository name: `fincash-test`. Choose **Public**. Click **Create repository**.
3. On the new repository's page, click **uploading an existing file**. Drag in `index.html`,
   `config.js` and `README.md` from this folder (put them at the top level, not inside a folder).
   Click **Commit changes**.
4. Go to **Settings** → **Pages** (left menu, under "Code and automation").
5. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
6. Under **Branch**, choose **main** and **/ (root)**, then click **Save**.
7. Wait 1–2 minutes and refresh the Pages settings. When it says
   "Your site is live at https://ptlpranav2504.github.io/fincash-test/", open that link.

To change `config.js` later: open it on github.com, click the pencil icon, edit, **Commit changes**.
The live page updates within a minute or two.

---

## Google Cloud setup (free)

All of this is free. Google's console sometimes renames menus, so the wording may differ slightly.

1. Go to https://console.cloud.google.com/ and create a project (for example "fincash-test").
2. **APIs & Services → Library**: enable **Google Sheets API**, **Google Drive API** and **Google Picker API**.
3. **Google Auth Platform** (also called "OAuth consent screen"):
   - Audience: **External**, publishing status **Testing**.
   - Add **both** Google accounts you will test with as **test users**.
   - Data access: add only the scope `https://www.googleapis.com/auth/drive.file`.
4. **Clients → Create client** → type **Web application**.
   - Authorized JavaScript origins: `https://ptlpranav2504.github.io` (no path, no trailing slash).
   - Copy the **Client ID** into `CLIENT_ID` in `config.js`.
5. **APIs & Services → Credentials → Create credentials → API key**.
   - Restrict it: Website restriction `https://ptlpranav2504.github.io/*`, API restriction **Google Picker API**.
   - Copy it into `API_KEY`.
6. Find the **Project number** (digits only) on the project's Dashboard or in **IAM & Admin → Settings**.
   Copy it into `PROJECT_NUMBER`.

---

## How to run the test

You need two Google accounts: **A** (the group admin) and **B** (a member).

1. Open the page. Click **Sign in with Google** and sign in as **A**.
   Check the line says only the drive.file permission was given.
2. Click **Create test Sheet**. Open the link to see the row (today, Coffee, 5.00).
3. Type **B**'s email and click **Share with another account**. Note the Sheet ID it shows.
4. Click **Sign out**, then **Sign in with Google** as **B**.
5. **Do this step before step 6:** paste the Sheet ID into **Try without picking**.
   If you pick the Sheet first, the app gets access and this test no longer means anything.
6. Click **Open a Sheet someone shared with me**, choose "Fincash sharing test"
   (type its name in the picker's search box if needed). It should read the Sheet and add
   a row (today, Lunch, 12.00).
7. Optional: click **Try without picking** again with the same ID. It should now work, because
   picking gave the app access to that file.

### What to report back
For each step: PASS or FAIL, and for any FAIL the grey raw error text under it.
The key answers:
- Step 3: can the admin share using only drive.file?
- Step 5: does Google block the member without the picker?
- Step 6: can the member read **and** write after picking?

When finished, delete the test Sheet from Drive A and, if you like, the `fincash-test` repository.

## Android test app
`download.html` (https://ptlpranav2504.github.io/fincash-test/download.html) offers `fincash-<build>.apk` (the calm app) and `celsior-<build>.apk` (the full app), test builds (a new file name per build, so no cached copy is served).
It is a copy of the private repo's latest test build, made by hand: it does not update by itself.
