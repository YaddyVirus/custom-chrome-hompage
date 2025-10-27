# Yadullah's Custom Homepage (Aesthetic New Tab)

A minimal, focused new-tab replacement that puts a large centered clock and date up front, shows fixed-location weather (New Delhi), and includes a bottom-centered panel with a To‑Do list and an RSS reader (default feed: https://www.makeuseof.com/feed/). The extension is designed to run as a Chrome extension (manifest v3) and ships with a small JS app that fetches and renders RSS items (with thumbnail, title, author and publish date) and provides a simple to‑do UI.

Important: this extension is intended for local/personal use. Because Chrome extensions disallow remote scripts/styles in extension pages, all vendor files (Bootstrap, Bootstrap Icons, fonts) must be stored locally in `vendor/` as described below.

Features
- Big centered clock with bold AM/PM pill and date above the time.
- Fixed-location weather for New Delhi (uses OpenWeather API; prompts for key if not set).
- To‑Do list with add, complete, delete, reorder (drag), and persistence (localStorage / chrome.storage).
- RSS reader with default feed (MakeUseOf), article thumbnail extraction, author and readable publish timestamp.
- CORS fallback to a public proxy (AllOrigins) if the feed provider blocks client-side requests.
- Dark, low-contrast theme optimized for new-tab use and readability.

Files included
- `manifest.json` — extension manifest (v3) with safe CSP for extension pages.
- `index.html` — main page markup (uses local vendor CSS/JS).
- `style.css` — theme and layout (clock, weather, panels, lists).
- `main.js` — app logic (clock, weather, RSS fetch/parse, to-do).
- `vendor/` — (not included in repo by default) put local copies of:
  - `vendor/bootstrap/bootstrap.min.css`
  - `vendor/bootstrap/bootstrap.bundle.min.js`
  - `vendor/bootstrap-icons/bootstrap-icons.css`
  - `vendor/bootstrap-icons/fonts/bootstrap-icons.woff2` (or fonts used by icons)

Quick install (local testing)
1. Clone or copy the repository to a local folder:
   - via GitHub UI: create repo and upload files
   - or via CLI (example)
     ```
     git clone https://github.com/YOUR_USERNAME/yadullah-custom-homepage.git
     cd yadullah-custom-homepage
     ```
2. Add vendor files locally (required due to extension CSP). From the extension folder run (or download by browser):
   ```
   mkdir -p vendor/bootstrap vendor/bootstrap-icons vendor/bootstrap-icons/fonts

   # Bootstrap CSS & JS
   curl -L -o vendor/bootstrap/bootstrap.min.css https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css
   curl -L -o vendor/bootstrap/bootstrap.bundle.min.js https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.bundle.min.js

   # Bootstrap Icons CSS + woff2 font
   curl -L -o vendor/bootstrap-icons/bootstrap-icons.css https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css
   curl -L -o vendor/bootstrap-icons/fonts/bootstrap-icons.woff2 https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/fonts/bootstrap-icons.woff2
   ```
   If `curl` is not available, download those files in a browser and place them under `vendor/` with the same paths.

3. (Optional) Set OpenWeather API key:
   - The extension prompts for it if needed. For quick local testing, you can store it in localStorage:
     ```js
     localStorage.setItem('openweather_key', JSON.stringify('YOUR_OPENWEATHER_KEY'));
     ```
   - Or in Chrome extension context use `chrome.storage.sync.set({openweather_key: 'YOUR_KEY'})`.

4. Load the extension in Chrome:
   - Open `chrome://extensions/` → enable Developer mode → "Load unpacked" → choose the project folder.
   - Open a new tab to see the page.

Notes about CSP, vendor assets, and RSS/CORS
- Chrome extension pages are not allowed to execute remote scripts. You must host CSS/JS/fonts locally inside the extension directory (`vendor/`) — DO NOT include CDN <script> or <link> tags that reference external origins.
- The manifest includes `connect-src 'self' https:` so the app can fetch arbitrary HTTPS RSS feeds. However, many feed servers don't send Access-Control-Allow-Origin headers, and the browser blocks direct fetches (CORS). The app will:
  - try a direct fetch first, and if that fails, fall back to the public AllOrigins proxy (https://api.allorigins.win) to fetch the feed.
  - For privacy / reliability, you may prefer deploying your own small serverless proxy (Cloudflare Worker, Netlify function, etc.) and replacing the proxy URL in `main.js` (search for the AllOrigins URL).
- If you want a more locked-down connect-src policy later, replace `https:` with explicit hosts — but then every feed/proxy domain must be added.

Development notes
- The app stores To‑Do and feeds in `chrome.storage.sync` if available; otherwise it falls back to `localStorage`.
- Default feed list includes `https://www.makeuseof.com/feed/` on first run unless you already have saved feeds in storage.
- To debug: open DevTools on the new-tab page (right-click → Inspect) and check Console/Network. Logs are prefixed with `app:`.

Suggested repository additions
- `README.md` (this file) — usage & install (you can edit to add screenshots).
- `.gitignore` — ignore e.g. vendor zipped files if you prefer to keep them out of the repo (but remember: vendor must be present for the extension to work locally).
- `LICENSE` — choose an appropriate license (MIT is common for personal projects).

Example `.gitignore` (recommended)
```
node_modules/
.DS_Store
*.log
```

Publishing
- To publish this as a Chrome Web Store item you will need to bundle/minify assets, remove debugging code, and provide icons/screenshots and privacy policy as required by the store.
- For personal use you can load the unpacked extension locally as described above.

Support & customization
- Want the clock positioned differently, or AM/PM styling changed? I can tweak `style.css` values (top offset / font sizes).
- Want a private proxy snippet (Cloudflare Worker) instead of AllOrigins? I can provide a short Worker script you can deploy.

---

I've created this README.md file with installation, configuration, CSP and CORS guidance, and development notes tailored to the extension files you asked me to prepare. If you'd like, I can also:
- produce a ready-to-copy `README.md` as a file in the repo (I already did — above),
- generate a minimal `LICENSE` and `.gitignore` for the repo,
- or produce a small Cloudflare Worker proxy script and instructions to deploy it (recommended if you don't want to rely on a public proxy).
Which of those would you like next?# custom-chrome-hompage
