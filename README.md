# NØUR — Foundation PWA (v0.1.1)

A mobile-first Progressive Web App foundation. Includes local tasks, vocabulary, notes, game tracking, FPL team-ID storage (preconfigured for entry 4755138), and JSON backup/restore.

## Run locally
Serve this folder over localhost (service workers require localhost or HTTPS). For example, with Python installed:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Install on Android
Deploy the folder to an HTTPS host, open its URL in Chrome, then use **Install app** or **Add to Home screen**. A secure HTTPS origin is required for service worker/offline support.

## Current limits
- Data is stored in this browser on this device. Clearing browser storage can remove it; export backups regularly.
- FPL team ID 4755138 is preconfigured and saved locally. Live FPL API integration is not implemented yet; no team statistics are claimed in this build.
- Icons and app-store packaging are not included in this foundation build.

## Next development milestones
1. Create app icons and refine install metadata.
2. Add English practice sessions, review scheduling and pronunciation resources.
3. Integrate FPL data safely and build team/fixture/gameweek views.
4. Add optional encrypted cloud sync and robust backup/restore.
5. Test on the target Android device and improve accessibility/performance.


## Version 0.3.0 updates
- Added a global Undo button for the latest saved changes (up to 30 steps, stored on this device).
- Added a visual starting-XI pitch in Fantasy Lab.
- Added date-based daily prompts across English Lab, Daily Command, Knowledge Vault, Gaming Zone and Fantasy Lab.
- Fantasy team data refreshes automatically when Fantasy Lab is opened, and can still be refreshed manually.

Daily prompts rotate locally by date; they are not live external news feeds. Fantasy statistics are fetched from the public Fantasy Premier League API when the section loads.


## Version 0.3.1 fixes
- Undo now starts with an initial saved state, so the first change can be undone.
- Fantasy picks fall back to the most recent gameweek whose public picks are available, instead of leaving the pitch empty when the current gameweek is not yet published.
- Player rows show gameweek points when live data is available and season totals separately.
- Service-worker cache version bumped so the new app files replace the previous cached build.
- Daily prompts continue to rotate by date across the app sections; these are local prompts, not live external news.
