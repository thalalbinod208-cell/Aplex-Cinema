# Frontend, backend and URL/API notes

## Android frontend

- `app/` is the Kotlin/Jetpack Compose Android application.
- Main screens live in `app/src/main/java/com/example/ui/screens/`.
- Catalog, playback, update and optional cloud clients live in
  `app/src/main/java/com/example/data/remote/`.
- The app id is `com.aplex`; the source version is declared in
  `app/build.gradle.kts`.

## Catalog and playback source

- Default catalog origin: `https://hdplay4u.net` (see
  `BackendUrlPolicy.DEFAULT_BASE_URL`).
- Search uses `/api/search.php?q=…&per_page=30&page=…`.
- Provider/category URLs are built by `CatalogUrlBuilder`; the selected base
  URL is normalized and allow-list checked before requests.
- Detail pages and playback sources are treated as untrusted input. URL guards
  reject unsafe hosts, credentials and local/private network targets.
- Media requests may need per-session Referer/Range headers. The Android player
  handles direct HLS in a restricted WebView and MP4/MKV in `VideoView`.

## Optional Aplex Cloud

- Worker API: `https://aplex-api.aplex-cinema.workers.dev`
- Auth origin: the Neon Auth endpoint configured in `AplexCloud.kt`.
- Worker routes: `/health`, `/api/config`, `/api/sync`, `/api/notifications`,
  `/api/backup` (including an individual backup id), `/api/devices` (and
  `/api/devices/:id`), `/api/profiles`, `/api/account`, `/api/sign-out` and
  `/api/me`.
- Cloud sync is opt-in and authenticated. Worker/database credentials belong in
  the deployment provider's secret store; client signing passwords belong only
  in the ignored local signing file or environment variables.
- Worker source and database schema are under `cloud-backend/worker/` and
  `cloud-backend/schema.sql`.

## Other external URLs

- Update metadata and release downloads use the Aplex GitHub repository.
- Poster/backdrop metadata uses TMDB image URLs; trailer links are validated
  before opening.
- Never add API tokens, passwords, cookies or private keys to this document.
