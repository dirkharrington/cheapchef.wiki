# Deployment and GitHub Pages

CheapChef includes automated GitHub Actions workflows for deploying the static app to **GitHub Pages** and keeping your **GitHub Wiki** synced with `docs/wiki/`.

---

## 1. GitHub Pages Deployment (`.github/workflows/deploy-pages.yml`)

Every push to `main` (or manual `workflow_dispatch`) triggers the Pages workflow:

1. Installs dependencies with `npm ci` on Node 22.
2. Runs `npm run typecheck` and `npm test` as CI gates.
3. Builds the frontend with static-mode environment variables:
   ```bash
   VITE_BASE_PATH="/${{ github.event.repository.name }}/"
   VITE_STATIC_MODE="true"
   npm run build
   ```
4. Uploads `dist/client` via `actions/upload-pages-artifact@v3` and deploys via `actions/deploy-pages@v4`.

### One-Time Repository Setup
In GitHub:
1. Open **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Once the workflow succeeds, the app is live at `https://<username>.github.io/cheapchef/`.

### What Works in Static GitHub Pages Mode?
- **Live ZIP Code BOGOs:** Works directly in the browser because Flipp's `backflipp.wishabi.com` API serves `Access-Control-Allow-Origin: *`.
- **Manual Paste & Sample Deals:** 100% client-side.
- **7-Day Menu & Shopping List:** Powered by the built-in 26-recipe Local Recipe Matcher (`localStorage` persists state across reloads).
- **Gemini AI:** Disabled in static builds so no API key is ever exposed in client-side JavaScript.

---

## 2. Self-Hosting Full-Stack Mode (With Gemini AI)

If you want Gemini (`gemini-2.5-flash`) AI menu generation in production, deploy the Node/Express server instead of static Pages:

```bash
npm ci
npm run build
PORT=3001 GEMINI_API_KEY=your_key npm start
```

Express serves `dist/client/` and handles `/api/*` routes on the same port (`PORT`, defaulting to `3001`), keeping `GEMINI_API_KEY` strictly on the server.

---

## 3. Syncing Documentation to GitHub Wiki (`.github/workflows/sync-wiki.yml`)

All Wiki pages are version-controlled inside `docs/wiki/`. The `Sync Wiki` workflow automatically pushes `docs/wiki/*.md` to `https://github.com/<owner>/<repo>.wiki.git` whenever files under `docs/wiki/` change on `main` (or on `workflow_dispatch`).

### Initializing GitHub Wiki (First-Time Only)
GitHub does not create the underlying `.wiki.git` repository until you save one initial page in the UI:
1. Open your repository's **Wiki** tab on GitHub.
2. Click **Create the first page** and click **Save Page**.
3. Go to **Actions → Sync Wiki → Run workflow** (or push any edit under `docs/wiki/`).

All pages (`Home`, `_Sidebar`, `_Footer`, and every guide) will immediately populate the GitHub Wiki tab.
