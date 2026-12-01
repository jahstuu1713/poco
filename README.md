# POCKET

A simple, offline-capable personal finance tracker.

## Included
- Header bar removed for a cleaner, full-width app layout
- Quick income and expense logging
- Separate built-in and custom income/expense categories
- Transactions, budgets, savings goals and analytics
- Activity-based savings and spending insights
- Daily rotating dashboard greeting
- Appearance controls: dark/light/system, accent colours, custom accent, bundled background artwork, personal image background, font styles and glass/transparency controls
- Currency display preferences
- Local data storage, JSON backup export/import
- PWA manifest, app icons and service worker for offline use after the first successful online visit

## Deploy with GitHub Pages
1. Extract this ZIP.
2. Open the `POCKET` folder.
3. Upload the *contents* of `POCKET` into the root of your GitHub repository. `index.html` must be at the repository root, alongside `manifest.webmanifest`, `sw.js`, `icons/` and `backgrounds/`.
4. In GitHub, open **Settings → Pages** and enable deployment from your main branch and root folder.
5. Open the HTTPS Pages URL once while online. The service worker will cache the app shell and bundled backgrounds for offline use.
6. On iPhone, open the URL in Safari, tap Share, then Add to Home Screen. On Windows, use Chrome or Edge's Install app option.

## Important notes
- POCKET stores records in the browser on the device. It does not connect to a bank or sync data to a cloud account.
- Export a JSON backup before clearing browser data or changing devices.
- A custom uploaded background is stored locally in the browser and is not included in JSON transaction backups.
- Currency selection changes display formatting only; it does not convert existing amounts using exchange rates.
- The first visit and initial offline cache require an internet connection. The app shell and included background artwork are cached for later offline use.
- Uploaded custom backgrounds are local to the device and browser where they were selected.
