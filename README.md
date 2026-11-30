# My discipline system

A habit tracker that runs as its own website (GitHub Pages), installs on your phone like an app, and syncs your ticks to your own Google Sheet.

## Files
- `index.html` – the tracker
- `manifest.webmanifest`, `sw.js`, `icons/` – make it installable and work offline
- `apps-script/Code.gs` – the sync script that goes inside your Google Sheet (do NOT upload your real key to GitHub)

## Setup (about 15 minutes)

### 1. Google Sheet + sync script
1. Create a new Google Sheet, name it "Discipline tracker".
2. Extensions → Apps Script. Delete what's there, paste in `apps-script/Code.gs`.
3. Change `SECRET` on line 12 to your own long random key. Save.
4. Deploy → New deployment → type "Web app".
   - Execute as: **Me**
   - Who has access: **Anyone**
5. Authorise when asked, then copy the **Web app URL** (ends in `/exec`).

### 2. GitHub Pages
1. New repository, e.g. `tracker` (public is fine: no data or keys live in it).
2. Upload `index.html`, `manifest.webmanifest`, `sw.js` and the `icons` folder. Leave out `apps-script`, or keep it but never put your real key in it.
3. Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
4. After a minute your site is at `https://<your-username>.github.io/tracker/`.

### 3. Connect and install
1. Open the site → **Sync settings** → paste the Web app URL and your key → Connect.
2. On your phone, open the same address and connect it the same way once.
3. Add to home screen: iPhone Safari → Share → Add to Home Screen; Android Chrome → ⋮ → Install app / Add to Home screen.

## Updating later
- Changed `index.html`? Also bump `CACHE` in `sw.js` (e.g. `discipline-v2`) so phones load the new version.
- Changed `Code.gs`? Deploy → Manage deployments → edit → Version: New version. The URL stays the same.
