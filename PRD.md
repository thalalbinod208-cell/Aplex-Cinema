# Aplex Cinema — Product Overview (v1.0.1)

**Package:** `com.aplex` · **Public Release:** `v1.0.1` (`versionCode = 44`) · **Platform:** Android 7.0+ (`minSdk 24`)

## 1. Product Summary

Aplex Cinema is an offline-first movie and series browser with zero-ad playback and private in-app downloads. It does **not** host media; it indexes catalogs from approved mirrors, displays rich detail pages, plays streams inside a hardened player, and lets users save direct video or unsealed HLS VOD streams privately inside app storage (`filesDir/downloads/`). No account is required; Aplex Cloud sync is optional (quietly every 24 hours when signed in).

## 2. Core Flows

1. **Onboarding (4 pages):** Swipeable 3D Liquid Glass card deck powered by unified integer-harmonic `RepeatMode.Restart` draw/layer clocks (zero recomposition and zero `RepeatMode.Reverse` churn), dual crossing spotlights, aurora bloom, optical lens flare, 3-depth bokeh, traveling glass border glint, 3D flip deck, live 5-bar audio equalizer, comet-trail seekbar, gliding GPU dock highlight, 16-particle sparkle consent burst, and full Reduce Motion + AMOLED support.
2. **Unified Chrome, Animations & Spacing:** Original translucent Liquid Glass floating bottom nav pill (`0.34f/0.42f/0.54f`) hovering directly over scrolling posters with seamless warm aurora behind status bar and gesture handle (zero flat black strips), `consumeWindowInsets` double-inset fix, uniform `12dp` bottom breathing gap above the floating dock across all pages (`88dp` shared clearance), screen-scoped `AplexSessionRevealRegistry` + per-screen `AplexRevealPreset` GPU card/section entrances, poster fade-ins + shared shimmer, bookmark spring morphs, animated tabs/pills/FAQ/PIN/dialogs (including fixed `UpdatePromptDialog` entrance), cached off-composition resume progress, opaque Snackbar/Offline pill/NavigationRail backing, lossless `768×768` PNG brand logo (`FilterQuality.High`), `49dp` (+2%) orb aligned high (`top = 0dp`, `bottom = 12dp` gap), GPU-translated bottom nav capsule, and `@Preview` composables for key screens/states.
3. **Discover:** Unified Search + Browse (`Categories`, `Trending`, `Top Rated`, `Collections`), 16 backend feeds (14/16 on fast JSON API), multi-filter sheet (type, language, genre, year, rating), voice search, mood chips, Surprise Me, and pull-to-refresh.
4. **Detail:** Clean single-fade hero backdrop (dark scrim + centered loading orb while loading, real wide banner scaled cleanly via one-shot `heroSettleZoom`, soft ambient poster glow fallback only if missing or failed), top-right Official Download button & bottom sheet, uniform compact pills (`Languages`, clickable `Genres` & `Director`, `Released`, qualities), season filter tabs, episode watch progress + quick download button, cast portraits, trailer link, and `More Like This`.
5. **Private In-App Downloads, Background Service & Library:** Dedicated `Settings → Downloads` page with poster thumbnails, quality/subtitle badges, live progress, offline in-app playback (with auto-loaded `.vtt` subtitle sidecars), Retry/Cancel/Delete/Clear All, and clean active/saved counts. Direct MP4/MKV/WebM and unsealed HLS VOD (optional `AES-128` decryption) save strictly inside `filesDir/downloads/` (zero storage permission), queue behind a 2-slot active concurrency semaphore inside a `dataSync` Foreground Service with `WAKE_LOCK` + notification `Cancel` action, enforce `4 GB` cap / `512 MB` free-space checks, and support `Range` / truncated HLS segment resume.
6. **Player, Universal Box-Free Subtitles & Audio:** Clean black first open (no poster flash or forced autoplay), translucent Liquid Glass center Play/Pause orb, unified box-free fixed-size Compose subtitle engine supporting `hls.js` canonical track keys, CEA-608/708 `NON_NATIVE_TEXT_TRACKS_FOUND`, same-origin `iframe` discovery + CSS injection, paused-seek cue resync, native `MediaPlayer` API 24+/28+ timed/subtitle listeners, offline VOD subtitle sidecars, external UTF-8/UTF-16/Windows-1252 `.srt`/`.vtt` binary-search lookup (`SubtitleIndex` + `X-TIMESTAMP-MAP`), and cross-origin iframe utility dock with manual subtitle clock & `±0.5s` offset (`2.4dp` rounded dark outline, zero background box by default, size & box toggles enabled), proportional Fit default on open, clean volume lock + safe `+4 dB` `LoudnessEnhancer` dialogue boost, uniform 34dp horizontal stadium dock pills snapped whole-button edge-to-edge, swipe-to-seek, hold-`2x` speed, real PiP Play/Pause/`±10s` controls, 3s server auto-failover, 5s cancellable Next Episode countdown, sleep timer, lock, and external open.
7. **Library, Notifications & Settings:** Centered `Filter Catalog` dialog with equal-width `HorizontalPager` sliders, sleek uniform 32dp Watchlist pills, 1,000-title History (backed by Room `v3` indexes) with per-item remove + Undo snackbars, Offline Catalog Sync with paged provider status slider, automatic 3-hour `JobScheduler` New Release checker with real-image `BigPictureStyle` notifications, real-poster download notifications, custom circular shortcut icons, AMOLED pure black theme, Screen Privacy (`FLAG_SECURE`), App Lock PIN (`v3$` PBKDF2-HMAC-SHA256) + Change PIN, SAF local JSON backup, local crash log viewer, Help & Support (`v1.0`-only changelog), and updated `25 Dec 2026` Legal pages.

## 3. Cloud & Backend Summary (Worker v15 Live + Local Hardening)

- **API:** `https://aplex-api.aplex-cinema.workers.dev` (live Cloudflare Worker **v15** deployed `2026-12-25`; updated `createWorker` / `schema.sql` hardening verified locally pending deployment)
- **Database & Auth:** Neon Postgres + Neon Auth (opt-in **Google Sign-In** via Better Auth system browser OAuth + `aplex://auth/callback` / `127.0.0.1` verifier exchange; zero email/password form in app)
- **Hardening:** Parameterized SQL scoped per user with composite user/updated-at indexes, `SESSION_TOKEN_RE` cookie extraction + SHA-256 session cache purged on sign-out/account deletion, timestamp clamping, CSRF origin + `X-Aplex-Client: android` checks, strict CORS, rate limiting, `authBaseUrl` removed from public `/api/config`, security headers (`nosniff`, `no-store`, `no-referrer`, `X-Frame-Options: DENY`), atomic transactional quotas (`pg_advisory_xact_lock`) for backups (10 backups / 12 MB) and profiles (10/user), and batched Android sync uploads (`<= 250` rows / `<= 512 KB` per request).

## 4. Verification Baseline (v1.0.1, build 44 — refreshed 26 Dec 2026)

- Android unit tests: **120 passed, 0 failed, 0 errors, 0 skipped** (27 suites via `:app:testDebugUnitTest`)
- Worker syntax & unit tests: **5 passed, 0 failed, 0 skipped** (`npm run check && npm test` in `cloud-backend/worker`)
- Release lint: **0 errors**, 188 warnings, 1 hint (`:app:lintRelease`)
- Release APK: **`Aplex.apk`** (**2,863,214 bytes**), V2 + V3.0 signed, SHA-256 `205bb42af867b07b5b18921cb62d2109ccbeddb497580df07f69cb80f7a58926`
- Room schema: **`v3`** (`MIGRATION_1_2` + `MIGRATION_2_3`, `3.json` exported via KSP)
- Live Worker endpoints and CORS checked against live v15 (`2026-12-25`); updated local Worker source passes local mocked `node:test` (`5/5`) pending deployment.
- Real-device visual/R8 smoke QA remains recommended since no physical `adb` device test was run in this environment.

## 5. Known Out-of-Scope Items

- Media3/ExoPlayer migration, Chromecast SDK, BiometricPrompt, WorkManager scheduler, SQLCipher, certificate pinning, Android TV Leanback, multi-profile UI, and Hindi/Nepali translations.
- Source code is **not** hosted in this public release-only repository.
