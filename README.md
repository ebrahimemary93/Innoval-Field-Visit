# Innoval Field Visit

The Innoval Field Visit web app (PWA), served by GitHub Pages at
https://ebrahimemary93.github.io/Innoval-Field-Visit/

## Files
- `index.html` — the whole app. Config lives near the top of the main script:
  `INNOVAL_SUPABASE_URL`, `INNOVAL_SUPABASE_PUBLISHABLE_KEY`, and `APP_VERSION` (update checker).
- `sw.js` — offline shell cache. Bump its cache name with every release.
- `version.json` — what the app's "Check for Update" reads. Keep `version` equal to `APP_VERSION`.
- `announcements.json` — in-app announcements (empty list = none).
- `OneSignalSDKWorker.js` — web push worker.

## Releasing
1. Change `APP_VERSION` in `index.html`, the cache name in `sw.js`, and `version` in `version.json` to the same number.
2. Android APKs are not kept in the repo: attach them to a GitHub Release as `Innoval-Field-Visit.apk`.
   `version.json` links to `releases/latest/download/Innoval-Field-Visit.apk`.

## Only the publishable Supabase key belongs here
Never put a `service_role` / `sb_secret_` key or the database password in this repository.
