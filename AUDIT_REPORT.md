# Aplex Cinema — Complete App Audit Report

**Historical baseline:** 24 Dec 2026 · **Package:** `com.aplex` · **Version:** 1.15.5 (code 26)
**Public release baseline:** https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/tag/v1.15.5

## Current Follow-up Audit (v1.15.17, code 38)

**v1.15.17 includes the latest local player, quality and History-screen fixes.**

- Player starts in Fill mode. HTML video uses `object-fit: fill`; native
  direct video is stretched non-uniformly to the player viewport after its
  dimensions are known. This intentionally changes the picture's proportions
  to remove black gaps, as requested.
- Settings no longer offers 480p as a default quality. An older saved 480p
  default migrates to Auto Max; per-stream quality choices remain available
  in the player.
- Detail parsing collects quality levels from the item and every stream,
  deduplicates and sorts them highest-first. Credits & Quality now displays
  every available level as wrapping chips instead of a single metadata label.
- History's Continue Watching row calculates card width to fit three large
  cards across, with more items available by horizontal swipe. History title
  and subtitle are centered independently of its back and clear buttons.
- Final verification: `:app:testDebugUnitTest` passed with **82 tests, 0
  failures, 0 errors, 0 skipped**; `:app:lintRelease` passed with **0 errors
  and 149 warnings**; `:app:assembleRelease` succeeded. APK: **2,904,022
  bytes**, SHA-256
  `97f16d678089e30616b0ced57a9950a7b34eb52a5d5dad6d5b9727df4add17f5`,
  package `com.aplex` v1.15.17 (code 38). `apksigner` verified v2+v3; signing
  certificate SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`.
- No Android device/emulator is attached, so live visual verification remains
  pending.

## Local Follow-up Audit (v1.15.16, code 37)

**v1.15.16 combines the remaining user-reported history, artwork, rating and
player-layout fixes.**

- Continue Watching history is observed eagerly by the ViewModel so a lifecycle
  unsubscribe/reset does not replace saved history with an empty transient
  state. Home shows a tagged restore indicator until Room's first persisted
  history query completes; the shelf stays in its expected location on return.
- Catalog parsing no longer copies poster URLs into the backdrop field when no
  wide image is supplied. Detail parsing also rejects poster/backdrop aliases,
  then prefers the real wide image from the detail payload. The detail hero
  displays the Aplex loading orb while the backdrop is loading and a broken
  image icon if its request fails.
- Rating parsing validates the provider value and drops non-finite, zero and
  out-of-range scores rather than showing a false `0.0`; positive scores remain
  formatted to one decimal.
- Player controls use `LocalWindowInfo` width for responsive layout. Wide
  landscape uses compact labels for the complete control set in one row;
  narrow portrait/landscape keeps the compact More menu rather than clipping
  the last chip. Added unit tests for layout modes.
- Regression coverage adds tests for missing/duplicate poster-as-backdrop,
  zero/positive detail ratings and landscape/compact player control modes.
- Final verification: `:app:testDebugUnitTest` passed with **75 tests, 0
  failures, 0 errors, 0 skipped**; `:app:lintRelease` passed with **0 errors
  and 148 warnings**; `:app:assembleRelease` succeeded. The signed release APK
  is **2,904,025 bytes**, SHA-256
  `54659958f6a56a8abf60e6297c637475ebca5f66f18bdf2efdf1837966069ee4`,
  package `com.aplex` v1.15.16 (code 37). `apksigner` verifies v2+v3 with the
  same upload certificate as the preceding releases (SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`).
- Android device/emulator is not attached. Visual/device-specific verification
  remains pending; source tests, lint and signed release build are used below.

## Local Follow-up Audit (v1.15.15, code 36)

**v1.15.15 makes Home shelves show exactly 3 cards per row cleanly.**

- The "AI Picks For You" and "Continue Watching" shelves used fixed 108dp
  cards, which showed three cards with a half-clipped fourth or right-edge
  card depending on screen width. Home shelves now compute each card width
  from the screen width, grid outer padding (12dp) and 10dp gaps so exactly
  one complete grid row fits edge-to-edge: **3 cards on phones**, matching the
  3-column Latest grid, and 4/5 columns on wider layouts.
- Both shelves use `Modifier.fillMaxWidth()` and the same computed
  `homeShelfCardWidthDp` shared with `HomeShelfWidthTest`; the peeking/clipped
  next card is gone.
- Final v1.15.15 verification: `:app:testDebugUnitTest` passed with **69 tests,
  0 failures, 0 errors** (including `HomeShelfWidthTest` filling 360/393/600/
  900dp viewports exactly); `:app:lintRelease` passed with **0 errors and 150
  warnings**; `:app:assembleRelease` succeeded. The signed release APK is
  **2,904,029 bytes**, SHA-256
  `6aea600cd9175fab05042ae7cf7306dd26d7232616dbe8123557df6e513f78c6`, package
  `com.aplex` v1.15.15 (code 36). `apksigner` verifies it (v2+v3) with the same
  upload certificate as v1.15.12 (SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`). No
  Android device/emulator was attached, so live visual verification remains
  pending.

## Local Follow-up Audit (v1.15.14, code 35)

**v1.15.14 fixes player first-open poster flash, forced autoplay and play/pause blinking.**

- The own-HLS player page no longer embeds `POSTER_URL`/`v.poster` or any
  title artwork, and site-page isolation strips `poster` attributes and
  backgrounds. Opening a title shows a clean black surface while connecting
  and before the first real `playing` event (the `<video>` stays at
  `opacity: 0` until playback actually starts).
- Removed forced autoplay from the own-HLS page (`MANIFEST_PARSED` and
  `loadedmetadata` no longer call `play()`) and from the site-page isolation
  focus script. Playback starts only from an explicit HUD Play tap.
- Removed app-level audio-focus requests for WebView/Chromium playback; the
  duplicate focus request caused an `AUDIOFOCUS_LOSS` callback that paused
  Chromium right after start, producing the poster → black and pause → play
  icon blink. Native VideoView keeps its API-26-guarded focus handling.
- `PLAYER_CONTROLLER_JS` now queues explicit Play until media is ready
  (`__aplexPlayRequested`), retries on `loadedmetadata`/`canplay`, cancels the
  queue on Pause, and uses a generation token (`__aplexPlaySeq`) so stale
  `play()` promise rejections cannot cancel a newer Play request. Telemetry
  reports `pendingPlay` so the HUD icon follows real state.
- Initial player state is paused (`isPlaying = false`) for both WebView and
  native VideoView pages; native direct files prepare and seek to the resume
  position but wait for Play, with pre-prepare Play/Pause intent preserved.
- Resume position still applies silently once metadata arrives; the initial
  "Resumed playback" pill was removed so no overlay pops over the black first
  frame. Tests updated in `OwnHlsPlayerHtmlTest` (poster/autoplay absence and
  play queue/token assertions).
- Final v1.15.14 verification: `:app:testDebugUnitTest` passed with **67 tests,
  0 failures, 0 errors**; `:app:lintRelease` passed with **0 errors and 150
  warnings**; `:app:assembleRelease` succeeded. The signed release APK is
  **2,904,036 bytes**, SHA-256
  `deeb7b2c7517001a889f321f6e06c1533c3e6df353cc13e5e867e4628a830ede`, package
  `com.aplex` v1.15.14 (code 35). `apksigner` verifies it (v2+v3) with the same
  upload certificate as v1.15.12 (SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`). No
  Android device/emulator was attached, so live visual verification remains
  pending; the fix was validated by the bug recording timeline, source review,
  unit tests, lint and the signed release build.

## Local Follow-up Audit (v1.15.13, code 34)

**v1.15.13 restores the classic Home feed density and translucent dock overlay.**

- Home's Latest grid again shows two poster rows at rest like classic Aplex:
  the Explore-by-mood block moved to idle Discover, the hero carousel is
  tightened from 238dp to 200dp, and the reserved 136dp dock gap was removed.
- The floating bottom dock overlays scrolling content again on every tab
  (Home, Discover, Watchlist, History, Settings) with a lighter glass fill
  (alpha 0.34/0.42/0.54) so posters and rows remain visible through it and no
  empty dark band sits beneath the footer.
- Each tab keeps 118dp bottom content padding so the last poster, row or
  settings control can scroll clear of the dock and stays reachable.
- Final v1.15.13 verification: `:app:testDebugUnitTest` passed with **65 tests,
  0 failures, 0 errors**; `:app:lintRelease` passed with **0 errors and 150
  warnings**; `:app:assembleRelease` succeeded. The signed release APK is
  **2,904,040 bytes**, SHA-256
  `38a1e6f0098e40f4ca56682b8a272cf86be125bffb1eea705297161549b8a618`, package
  `com.aplex` v1.15.13 (code 34). `apksigner` verifies it (v2+v3) with the same
  upload certificate as v1.15.12 (SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`).

## Local Follow-up Audit (v1.15.12, code 33)

**v1.15.12 published as a public GitHub release with a new signing key (see below).**

- Restored an opaque dark app canvas in all day/night and API 31+ themes; removed
  the translucent-window flag and wallpaper bleed-through from the ambient backdrop.
- App Lock setup dialog title/actions use centered alignment. The PIN keypad's
  formerly empty fourth-row slot is a visible, labeled **Clear** button; backspace
  remains available.
- On narrow phones, the player HUD shows quality, audio, captions, speed and
  highlighted Lock in one compact row; secondary actions remain available under
  More. Wider layouts keep the full swipeable control strip.
- Offline Sync provider chips use tighter spacing, stronger glass contrast and
  single-line labels so six providers fit cleanly on a phone-width row; remaining
  providers stay reachable by horizontal swipe.
- Home, Discover, Watchlist, Settings and History headers now live in their
  scrollable content, so the header moves fully off-screen with the page. The
  floating bottom dock is translucent Liquid Glass over the opaque app
  background, with screen content padded above it.
- Onboarding has one centered primary button with no Back button. The marked
  "Text size" label and "Default quality" header row were removed; the
  text-size selector and default-quality chips themselves remain in Settings.
- Player buffering hides center transport buttons; resume/seek feedback is moved
  above the bottom dock, and WebView play/pause uses explicit play or pause
  commands. Playback state resets for a newly opened stream.
- Full A–Z audit round (backend/API/database/UI/UX/player): error/buffering/seek
  overlays are mutually exclusive (transport hidden over error cards, debounced
  buffering flag shared with the HUD, own-HLS page no longer duplicates its error
  text); JS resume/seek queue until metadata ready; play() settle re-emits state;
  JW fallbacks for play/pause/seek/speed/mute; track/quality metadata signature is
  content-based; speed/mute/aspect reapplied on every fresh page; landscape dock
  collision reduced (seek pill raised, servers row hidden, center row lifted);
  seek-feedback timer restarts on repeated identical seeks with correct icons.
- Settings/App Lock: 480p chip restored, text-scale snaps to a chip value,
  selected-state semantics on chips, provider status announced, App Lock keypad
  shows a live lockout countdown with locked keys on short screens, settings PIN
  dialog gains Clear + IME Done + busy-gated dismiss, and Help/Legal/Update
  dialogs sit on an opaque base under the glass.
- Backend/database: DAO reads newest-first for sync; Room list fields now store
  JSON arrays (legacy comma-split still reads); cloud synopsis capped; private-host
  URL guards added at Coil, HLS-variant, quality-swap, trailer and image sinks;
  mirror auto-heal restricted to the www/non-www variant of the same host; Worker
  sync/backup limits raised (8 MB/12 MB), push sorts newest-first before slicing,
  optional Neon Auth table deletes are best-effort, env validation + JSON errors,
  `/health` rate-limited, `/api/config` no longer publishes the auth base URL;
  update verifier uses `Long` version codes, surfaces failure reasons, and the
  checker verifies the final redirect host. Residuals accepted/documented: cloud
  cookie still in private prefs (backup disabled), broad CDN cleartext exceptions
  kept for playback compatibility, and no instrumented Room migration test yet.
- Added local `BUILD.md` and `API.md`. Release signing now accepts a local,
  ignored `local-signing.properties` file or environment variables; no signing
  passwords or service secrets are stored in tracked documentation.
- Rechecked manifest permissions, backup exclusions, TLS/cleartext policy, URL
  allow-lists, Room's explicit 1→2 migration and exported v2 schema. No trust-all
  TLS configuration or destructive Room migration fallback was found.
- Audit gap: the current JVM suite has no executable Room 1→2 migration test;
  migration SQL was reviewed but not device-tested in this environment.
- Final v1.15.12 verification: `:app:testDebugUnitTest` passed with **65 tests,
  0 failures, 0 errors**; `:app:lintRelease` passed with **0 errors and 150
  warnings**; `:app:assembleRelease` succeeded. The signed release APK is
  **2,904,035 bytes**, SHA-256
  `bd0295d416ee2a65da92f04448757f40d0d6535f5eb78ce8e03c3c92a7c45b57`, package
  `com.aplex` v1.15.12 (code 33). `apksigner` verifies it (v2+v3) with a **new**
  upload certificate (SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`) because the
  previous upload-key passwords were unavailable; its passwords live only in the
  ignored local `local-signing.properties`. The previous debug preview
  (`Aplex-v1.15.12-local-debug-preview.apk`) was superseded by this signed build.
  No Android device is attached, so on-device visual verification is still pending.

## Player Reliability Follow-up (v1.15.5)

1. **HLS byte-range playback:** The WebView interceptor previously forwarded the
   `Range` request but dropped the server's `Content-Range`, `Accept-Ranges` and
   partial `Content-Length` response headers. Byte-range variants/segments could
   therefore sit at 00:00 or repeatedly buffer. The player now preserves these
   headers and exposes them through CORS.
2. **Redirect safety and failures:** HLS requests use bounded, manual redirects
   rather than silently following CDN errors to unrelated pages. Same-host and
   `/range/` host-rotation redirects are allowed; unsafe or unrelated redirects
   stop cleanly. Connection/read timeouts are more tolerant of slow segments.
3. **Visible recovery:** The standalone HLS page uses the real title poster while
   connecting, reduces oversized buffer targets for mobile, retries transient
   network errors with a bound, recovers media errors a limited number of times,
   and reports terminal errors to the app with a one-tap retry instead of leaving
   an endless spinner.
4. **First-tile regression:** Added a regression test for the current live search
   API response shape to ensure the first title, poster, duration, age rating and
   watch link are retained.
5. **Verification:** 54 unit tests pass; response-header and redirect policies
   have dedicated tests, as does the own-HLS poster/error path. `lintRelease`
   reports 0 errors (147 warnings, 1 hint). Signed APK is versionCode 26 /
   versionName 1.15.5, size **2,883,213 bytes**, SHA-256
   `7f14569c11f0ad32c21642690aff80dad9d0ab929623151c7310247cc8666361`; signer
   certificate SHA-256 remains `2a3e583d…18aab6`, matching v1.15.4.

## Second Full Audit Hardening (v1.15.4, this round)

1. **Cloud backend hardening:** Worker now enforces CSRF protection (Origin/Referer
   allow-list plus `X-Aplex-Client: android` for native clients), strict JSON
   `Content-Type`, bounded per-IP rate limiting, authenticated `/api/sign-out`
   session revocation, transactional writes/deletes, record dedupe and
   server-preserved timestamps/tombstones, scoped device IDs, strict backup payload
   validation plus a 10-backup quota, UUID validation for backups/notifications,
   malformed-row sanitization, and cleanup of user data on account deletion.
   Backward compatible with v1.15.3 clients. Deployed live; verified with 26 live
   checks covering CORS, method/auth enforcement, CSRF, sync LWW/tombstones/
   validation/isolation, backup quota/cross-account isolation/deletion, notification
   validation, sign-out revocation and account deletion; temporary test accounts
   and data removed.
2. **Cloud client safety:** Aplex Cloud OkHttp client disables redirects and
   verifies response origins against the API/auth hosts; auth errors surface the
   server message; sign-out is best-effort server revoke followed by always
   clearing local session; explicit URL guards reject IPv6 literals, obfuscated/
   noncanonical IPv4, private/reserved ranges, internal/loopback suffixes,
   wildcard-DNS hosts and non-standard ports.
3. **Sync correctness:** Per-title last-write-wins progress timestamps, tombstones
   for cleared progress/watchlist/history deletions, pending local deletion
   persistence, structured setting timestamps with LWW merge, explicit
   rewind-to-start resets resume position, sub-500ms telemetry ignored and
   deterministic tie handling. Account/session changes clear cloud sync metadata
   without touching local library data.
4. **App Lock & deep links:** PBKDF2 PIN hashing moved off the main thread,
   immediate re-lock on background→resume, syncs/prefetch/deep-link consumption
   deferred while locked and resumed on unlock; deep links observed reactively via
   a StateFlow and deferred while App Lock is active.
5. **Player & quality:** hls.js 1.7.4 vendored locally and served through
   `shouldInterceptRequest`; CSP added to the own-HLS page; `fetchWithReferer`
   streams prefix + body and forwards Range/status/CORS headers. Quality labels
   centralized (`Auto Max`, `2160p 4K`, `1440p 2K`, `1080p FHD`, `720p HD`, `480p`,
   `360p`) across repository/ViewModel/HUD/WebView; resolution preserves preferred
   height with nearest fallback (ties prefer lower).
6. **Search & update checks:** Typing hints run off the main thread; dedicated
   search never rewrites a query when raw matches exist but are all hidden by the
   mature filter. Update checker handles 4-part/overflow versions and no longer
   marks failed checks as completed.
7. **Docs & legal alignment:** Privacy policy, FAQ, onboarding and changelog aligned
   with actual auto-sync, App Lock, age-rating and optional Cloud behavior.
8. **Verification:** all 49 unit tests pass (including new `QualityLabelTest`,
   `SyncPolicyTest`, `UrlGuardTest`, `AplexCloudJsonTest`, `UpdateCheckerTest`),
   `lintRelease` 0 errors (147 warnings, 1 hint), signed release APK rebuilt with
   the same upload key (cert SHA-256 `2a3e583d…18aab6`) so it installs over v1.15.3:
   **2,883,222 bytes**, versionCode 25 / versionName 1.15.4, SHA-256
   `bac27ad10a600c69a539e641020a4b5ebb6ced0afca91cb7d7e74a94e86d75f9`.

## Full Audit Hardening (v1.15.3, this round)

1. **Fake source-scan servers removed when a master is unlocked:** Parser
   section 3 (`VIDEO_SRC_REGEX`, inline `src`/`file`/`source` `.m3u8/.mp4/.mkv`
   strings) is now fallback-only like captured CDN resources and `/range/`
   scans. It never adds extra "Direct/HLS" chips over a real `__PA_PLAY__`
   master (which could select an ad clip or stale preview and cause a black
   screen). Added unit tests for both master-present and fallback paths.
2. **Playback URL safety / local-network guard:** New `UrlGuard.isSafeHttpUrl`
   (public `http`/`https` only, no credentials, no private/local/obfuscated
   hosts) backs `AplexAdBlocker.isSafeRemoteUrl`. `PlayerScreen` now validates
   every intercepted stream URL before `fetchWithReferer` OkHttp execution
   (and inside `fetchWithReferer` defensively); Elysianora host matching is
   exact/suffix instead of substring. `HdPlay4uDomBridge` only passes through
   safe public URLs on owned `hdplay4u` hosts or `/range/` paths. ViewModel
   playback entry points (`openPlayer`, `promoteDirectStream`,
   `switchPlayerServer`), resolved stream selection, and detail-page targets
   enforce the same guards; JS bridge stream promotion also checks the URL.
3. **Cloud backend hardening:** Worker `readJson` now enforces the byte limit
   via `Content-Length` and a streaming reader before full buffering, and
   rejects non-object JSON. Notification mark-read validates/dedupes UUIDs and
   joins existing notifications (malformed, unknown, or inaccessible IDs are
   safely ignored instead of causing a 500); `since` is sanitized. Sync push
   ignores malformed array records. Source and bundled worker deployed live.
4. **Legal/docs accuracy:** Privacy policy now describes optional Aplex Cloud
   accounts, what sync/backup stores, Neon Auth/Postgres/Cloudflare processing,
   and in-app account deletion. README updated for actual `REQUEST_INSTALL_PACKAGES`
   permission, plain Room + disabled backups (not SQLCipher), optional cloud
   sync, and current security guards. PIN comment corrected to PBKDF2.
5. **Verification:** all 35 unit tests pass (incl. new URL-guard and parser
   cases), `lintRelease` 0 errors, signed release APK rebuilt with same upload
   key (cert SHA-256 `2a3e583d…18aab6`, 2,659,125 bytes). Live Worker verified
   after deploy: `/health`, `/api/config`, `/api/sync` 401 unauth, plus a full
   temporary account lifecycle (sign-up, `/api/me`, sync push/pull, malformed/
   oversized body handling, notification validation, backup create/list/get/
   delete, account deletion, sign-in rejected afterward) — temp account data
   removed.

## Black-Screen / Fake-Server Fix (v1.15.2, this round)

1. **Fake "Direct MP4/HLS n" servers removed:** PerformanceResourceTiming
   entries (master + variant + audio + subtitle + segment `/range/` URLs)
   were each turned into a playable "server"; sorting could pick an
   audio-only playlist or raw segment as primary → black screen. Captured
   resource URLs are now fallback-only and only the first (master) is used.
   PA stream quality now takes the max rendition label.
2. **Series episodes:** episode links (`/series/<id>/s-03/ep-01`, text
   "01Title…") never matched the old text regex, so episode lists were
   empty and Next-Episode used a wrong index. Href pattern parsing added
   with longest-title dedupe (season-tab collisions) and SxxExx sorting;
   `MediaDetail.currentEpisodeLabel` (from PA `season`/`episode`) sets the
   correct start index; Next Episode and episode-row taps now resolve that
   episode's own unlocked master before switching.
3. **Own-HLS page:** CORS pass-through headers on intercepted `/range/`
   responses; page base URL follows the session referer (mirror-safe).
4. **UI polish:** buffering indicator moved below the top chrome (no longer
   covers play/pause); native-player errors surface Reload instead of
   silent black; server chips row already hidden for single-stream titles.
5. **Tests:** real `org.json` added as a test dependency (Android stub
   throws "not mocked"), covering `/range/` helpers, MIME sniffing, inline
   `__PA_PLAY__`, fake-server filtering, fallback master selection, episode
   href parsing/sorting and current-episode labels. All backend endpoints
   re-verified live (catalog, search API, watch/series pages, Cloudflare
   worker health/config, Neon Auth, hls.js CDN, TMDB, GitHub releases;
   GitHub API may 403 under unauthenticated rate limits — the updater
   already degrades silently in that case).

## Stream Unavailable Fix (v1.15.1, this round)

Live-verified against hdplay4u.net: search API, catalog, Aplex Cloud worker
(`/health`, `/api/config`) and the GitHub update API all respond 200. The
"Stream Unavailable" failures (e.g. Hail Mary, Avengers: Doomsday) had three
stacked causes, all fixed:

1. **Sealed streams never unlocked in detail:** raw server HTML carries
   `__PA_PLAY__.streams[].m3u8_url = ""` (sealed `k` blob). The fast OkHttp
   tier returned success on any non-blank synopsis, so the DOM-bridge unlock
   tier never ran. Tier 1 is now metadata-only fallback; Tier 2 (passive
   bridge polling until the site guard fills `m3u8_url`) is authoritative,
   and only playable results are cached. The bridge no longer clicks
   `bigPlay`, calls `__PA_UNSEAL__` on the sealed object, or forces
   `__PA_GUARD_OK__` (guard tampering), and no longer returns early on
   rendered-HTML length. The parser also reads the inline `__PA_PLAY__`
   payload and `item.video_url` directly.
2. **CDN host rotation broke the Referer interceptor:** stream hosts rotated
   `elysianora.top → uprising.best / zephyrine.top / …` serving disguised
   `/range/<token>.html|css|png|js` manifests. Without
   `Referer: https://hdplay4u.net/` the CDN 302s to google.com (verified
   live). Interception is now host-agnostic by `/range/` path; responses are
   closed properly (connection-leak fix), Range is forwarded, real status
   codes pass through, and MIME is sniffed from the body (`#EXTM3U`).
   Main-frame/watch-page loads stay native so site cookies/guard survive.
3. **Direct HLS now plays in the app's own hls.js page** (exposes
   `window.hls`, so quality/audio/subtitle telemetry works), with the site
   player as fallback that passively reports its unlocked master URL for
   promotion. Native VideoView is kept for plain MP4/MKV only.

Verification: `testDebugUnitTest` (28 tests incl. new range/MIME/inline
`__PA_PLAY__` cases), `lintRelease` and `assembleRelease` succeed; the
unlocked master for both screenshot titles fetches `#EXTM3U` with the site
Referer and redirects to google.com without it.

## Playback Routing Follow-up (24 Dec 2026)

1. **Direct HLS was misrouted:** `openPlayer` ignored the stream's `isDirectMedia`
   flag and only recognized MP4/MKV/WebM extensions. HLS manifests were therefore
   loaded as web pages. Player routing now honors stream metadata and recognizes
   `.m3u8`/`.m3u` URLs.
2. **Required Referer was lost:** opening or switching servers discarded the
   source server's Referer. The player now carries it through to direct playback;
   captured CDN URLs also inherit the source-page Referer.
3. **Verification:** all 24 JVM unit tests pass; `lintDebug`, `assembleDebug`,
   `lintRelease`, and `assembleRelease` succeed. Lint reports zero errors.
   The prior Robolectric smoke test was removed because Robolectric's native
   runtime is unsupported on this Linux/aarch64 build host.

Live third-party stream availability was not tested; app code cannot restore a
stream that the provider has removed or that the network blocks.

## Crash Fixes (this round)

1. **Update-version compare bug (root cause):** `parseVersionCode("1.1.0") = 1010000`
   was compared against `VERSION_CODE = 2`, so "update available" was always true.
   Fixed: compare encoded latest vs encoded current `VERSION_NAME`.
2. **Startup freeze:** auto update-check now runs silently in the background
   (12h throttle). The loading popup only appears for manual checks from Settings.
3. **AI Picks recompute jank:** picks are memoized by first-item id now, not by the
   whole catalog state, so endless-scroll appends don't recompute fuzzy rankings.
4. **Download cancellation:** `CancellationException` is rethrown correctly;
   installer-open failures now show a user message instead of failing silently.
5. **Lint `InlinedApi`:** `ACTION_MANAGE_UNKNOWN_APP_SOURCES` is an inlined string
   constant and is only reachable when install permission is missing (never pre-API 26);
   annotated with an explanatory `@SuppressLint`.

## Lint Result

- `:app:lintRelease` → **BUILD SUCCESSFUL, 0 errors**, 141 warnings + 1 hint
  (mostly benign: UseKtx style, dependency-newer-version notices, unused
  resources already shrunk by R8 `shrinkResources`, launcher-icon shape hints,
  PiP source-rect hint).

## Pages / UI / UX / Layout

- Home, Search, Watchlist, Settings, Detail, Player, Legal popup, Update popup,
  drawer + floating dock checked.
- Idle Search is a clean separate screen (no Latest grid/pagination).
- Grids: stable keys everywhere; placement (`animateItem`) animations removed after
  the title-overlap ghosting bug; poster cards now use fade/scale entrance only.
- Endless scroll appends next pages on Home + Search so rows stay complete;
  scroll position is preserved during appends (reset token only on explicit navigation).
- Touch targets: poster bookmark uses `minimumInteractiveComponentSize()`.

## API / Backend

- Catalog tiers: search API (`/api/search.php`) → OkHttp HTML → DOM bridge.
- Self-healing: on total failure the repository probes mirror hosts
  (www/non-www, .com/.net/.io), verifies the real site responds, persists the
  healthy base URL, and retries once. Search-API endpoint moves (404/410) or
  format changes fall back to HTML scrape with a 10-minute cooldown.
- Timeouts: connect 3s / read 4s / call 5s (fail-fast), connection pool 8.

## Animation / Effects

- Poster cards: fade + 0.96→1.0 scale entrance; press scale 0.96.
- Smart-search banners: fade + slide entrance. Update popup: fade + scale.
- Tab indicator: spring. Shield counter: AnimatedContent roll. Shimmer skeletons
  for catalog/search loading; loading-orbs for hero/detail/player buffering.
- Splash (API 31+): themed background + animated icon; pre-31 `windowBackground`.

## Text / Fonts

- Custom fonts present: Syne (display), Space Grotesk (headings),
  Plus Jakarta Sans (body) in `res/font` + `Type.kt` mapping.
- Title/subtitle single-line ellipsis in cards prevents layout overflow.

## Database

- Room v1: `watchlist` + `history` (history capped at 30 rows).
- Plain Room in private internal storage; `allowBackup=false` prevents extraction
  via backup. Genres are remembered on-device in preferences (schema unchanged,
  no destructive migration risk). SQLCipher deliberately not added: it would grow
  the APK by several MB and add an unrecoverable-key failure mode for marginal
  benefit while backups are already disabled.

## Security

- Manifest: `usesCleartextTraffic=false`, `networkSecurityConfig` (system CAs only),
  `allowBackup=false`, data-extraction rules, WebView metrics opt-out.
- Permissions: `INTERNET`, `ACCESS_NETWORK_STATE`, and `REQUEST_INSTALL_PACKAGES`
  (in-app update installer only).
- WebView (player + DOM bridge): file/content access disabled, file-URL access
  disabled; player mixed-content = compatibility (embed playback), bridge = never.
- Private/loopback hosts are blocked for navigation and base-URL saving (SSRF guard).
- Release: R8 minify + resource shrink, ProGuard keeps for Room/enums/JS bridges,
  signing passwords via environment variables (not committed).

## Update System

- Settings → "Check for Updates" manual check with centered animated popup
  (loading orb → result). Background auto-check on startup (12h throttle),
  popup only when a newer version actually exists.
- "Update Now" downloads the APK **inside the app** via DownloadManager with
  progress + cancel; install goes through FileProvider. If the unknown-apps
  permission is missing, the popup offers "Allow Permission" (system settings)
  and refreshes on resume, then "Install Now".
