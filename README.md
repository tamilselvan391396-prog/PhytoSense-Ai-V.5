# PhytoSense Tamil Farmer AI — front-end only

Pure static site (HTML + CSS + JavaScript). No Cloudflare Worker, no server. The browser calls the DeepSeek API directly (`https://api.deepseek.com`, model `deepseek-flash`, which accepts images).

## Deploy on GitHub Pages
1. Upload `index.html`, `styles.css`, `app.js`, `sw.js`, `manifest.webmanifest`, `README.md` and the `icons` folder to your repo (`main` branch).
2. Settings → Pages → Deploy from a branch → `main` / root → Save.
3. Open the site, expand **AI settings**, paste your DeepSeek API key (from platform.deepseek.com), keep model `deepseek-flash` and base URL `https://api.deepseek.com`, tap **Save settings**.

## Important
- The API key is typed into the app and kept only in that browser's localStorage. It is **not** in any file. Never commit a key to GitHub.
- Anyone who has your key can use your quota, so use a key with spending limits, and do not share the device/browser profile.
- The API must allow browser (CORS) requests. If you see a "Network/CORS error", DeepSeek is blocking direct browser calls from your site; in that case a small proxy (e.g. a Cloudflare Worker) is needed.
- Needs internet for AI; the app shell works offline.
- Results are suggestions, not lab-confirmed diagnoses.
