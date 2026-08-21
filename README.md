# APEX — Modular Coach × Scarci

Single-file training app: modular block-based programme (default: the recommended 50-week double-periodised sequence — every block adjustable to 2–6 weeks, reorderable, addable, removable) (two Hyrox race peaks, max strength + endurance), Scarci hypertrophy machinery (machines, drop sets, myo-reps, 20–22 sets/muscle/wk in hypertrophy blocks), tap-any-day live session logging, editable 1RMs with automatic % → kg targets, energy/TDEE tracking with calorie cycling, readiness gate, random workout generator, at-work goals, diet plan and charts.

Everything is in `index.html` — no build step, no dependencies. Data lives in the browser's localStorage on the device that uses it.

## Deploy to GitHub Pages

1. Create a new repository (e.g. `apex`)
2. **Add file → Upload files** → upload `index.html` → Commit
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save
4. Wait ~1 minute, then open: `https://<your-username>.github.io/apex/`

## Add to iPhone Home Screen

Open the URL in **Safari** → Share → **Add to Home Screen**. Launches full-screen like an app.

## Notes

- Keep it single-file — multi-file uploads via the GitHub web interface can silently break Pages
- To update: upload a new `index.html` over the old one — logged data is unaffected (it lives in the browser, not the file)
- Data is per-device — use **Export** on the Plan tab for backups (and before changing phones); **Import** restores
- This GitHub version needs a connection to load; the separate PWA zip (with service worker) is the fully-offline variant for Netlify
