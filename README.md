# ESHPETCO HSE Portal

A Progressive Web App for Incident Reporting, Permit-to-Work, and Inspection
management, built for ESHPETCO field operations.

## What's in this repo

```
index.html          the whole app (UI shell)
app.js               all application logic (auth, modules, storage)
manifest.json        PWA manifest (name, icons, colors, install behavior)
sw.js                 service worker (offline app-shell caching)
icons/                app icons (192, 512, maskable, apple-touch)
.nojekyll             tells GitHub Pages to serve files as-is (no Jekyll processing)
```

No build step, no dependencies — plain HTML/CSS/JS, deployable to any static host.

## Deploy with GitHub Pages (free, HTTPS included)

1. Create a new **public** repository on GitHub, e.g. `eshpetco-hse-portal`.
2. Upload all the files and folders above to the repo root, keeping the
   `icons/` folder structure intact.
   - Easiest: on the repo's main page, click **Add file → Upload files**,
     drag in everything from this bundle, and commit.
3. Go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and folder `/ (root)`, then **Save**.
6. GitHub will publish the site at:
   `https://<your-username>.github.io/eshpetco-hse-portal/`
   (takes 1–2 minutes on the first deploy — refresh the Pages settings page
   to see the live link once it's ready).

That's it — the link is HTTPS by default, which is required for the install
prompt and offline support to work.

## Installing it as an app

Once the GitHub Pages link is live:
- **Android / Desktop Chrome or Edge**: open the link, tap the **Install**
  button in the address bar (or the "Install App" button inside the portal
  itself).
- **iPhone / iPad (Safari)**: open the link, tap **Share → Add to Home Screen**.

## First login

Three roles, each with a 4-digit PIN (change these from **Settings** once
you're in):

| Role | Default PIN |
|---|---|
| Department Head Engineer | 1111 |
| HSE Engineer | 2222 |
| Field General Manager | 3333 |

## Data & backups

Data (incidents, permits, inspections) is stored in the browser via
`localStorage`, scoped to whatever domain hosts the app — so once it's live
on your GitHub Pages URL, records will persist across visits on that device.
Use **Settings → Export Backup (JSON)** regularly, and **Import Backup** to
restore or move data to another device/browser.

## Updating the app later

To ship changes: edit the files locally (or ask Claude to update them),
then upload the changed files to the same GitHub repo (or `git push` if
you're using Git directly) — GitHub Pages redeploys automatically on every
commit to the published branch.
