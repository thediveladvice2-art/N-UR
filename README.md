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
