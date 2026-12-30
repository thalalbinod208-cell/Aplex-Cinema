# Aplex Cinema — Complete App Audit Report

**Historical baseline:** 24 Dec 2026 · **Package:** `com.aplex` · **Version:** 1.15.5 (code 26)
**Public release baseline:** https://github.com/thalalbinod208-cell/Aplex-Cinema/releases/tag/v1.15.5

## Current Local Build & A–Z Audit (v1.0.8, code 52 — 28 Dec 2026)

- **APK:** `Aplex.apk` (**4,101,358 bytes**) · **SHA-256:** `99a99e6b55b455ffdc1b31c165a099e65213b4c3e238391bd1c162e3461a1765` · Signature V2+V3 verified, cert SHA-256 `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32` (in-place upgrade) · **141/141** Android unit tests pass.
- **One-server rule (user requirement):** every title now exposes exactly ONE stream server named **"Aplex Player"** with subtitle **"Max Quality · Max Speed"** — best-quality direct/HLS/embed for HDHub, best-resolution NetMirror stream otherwise, sealed page only when nothing resolves. No Server 1..N clutter anywhere (detail list, player session, downloads all share the single server).
- **NetMirror "not playing" root cause found + fixed:** v1.0.7 signed proxy URLs with the page `data-px` params (403 from streamhub-proxy; that signature is only for the same-origin relative proxy) and played them in native MediaPlayer (CDN 429 for non-Chromium stacks). Verified live against the site JS contract (`Xe()`): proxy suffix is now the **embed-response `exp`/`sig`** with `/?url=` path, and the single best MP4 plays in the app's **own WebView `<video>` page** (`buildOwnMp4PlayerHtml`, Chromium fetch) with one automatic fallback to the direct CDN URL (`StreamServer.variantUrl`, also what the downloader already prefers). `shouldInterceptRequest` explicitly bypasses OkHttp for webview-MP4 URLs. Downloads keep using the direct CDN twin.
- All v1.0.7 fixes (watchdog/hang, in-app trailer, no external player, HUD ghost, episode search/range) remain in effect. Worker deploy + Neon `neon_auth` DDL still pending from a PC (wrangler unsupported on android-arm64).

## Previous Local Build & A–Z Audit (v1.0.7, code 51 — 28 Dec 2026)

- **Package / Version:** `com.aplex` · **`1.0.7`** (`versionCode = 51`) · `minSdk 24` · `targetSdk 37`
- **APK:** `Aplex.apk` (**4,101,349 bytes**) · **SHA-256:** `0acc93526048a14e3ad27a09aadf70308651a27c80abec4216c9b5855ba727bd` · Signature V2+V3 verified, cert SHA-256 `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32` (in-place upgrade)
- **Tests:** Android unit tests **140 passed, 0 failed** (`:app:testDebugUnitTest`, incl. new `NetMirrorEmbedTmdbTest`); Cloud Worker **11/11 passed** (`node --test`)
- **User-reported fixes (screenshots: external/alag opening + "Connecting stream…" hang + HUD pill over detail):**
  - Everything now plays inside the app player: removed the HUD "Ext" external-player chip + `openCurrentExternally` ACTION_VIEW chooser; trailer no longer opens YouTube externally — new in-app `TrailerPlayerDialog` (full watch page in WebView, HTML5-fullscreen custom view, off-site navigations cancelled; `/embed/` avoided due to Error 153).
  - "Connecting stream…" infinite hang root causes fixed in `PlayerScreen.kt`: `onPageStarted` no longer resurrects watchdog-failed loads (`loadFailed=false` race), load watchdog re-arms per page attempt (`pageLoadAttempt`), new 45s hard timeout, new WebView stall watchdog (buffering + frozen position 20s → error card), controller forwards fatal `<video>` errors + `playing` recovery (`WebViewHelpers.kt`), focus poll extended 32→160 tries and accepts protocol-relative iframe srcs, WebView `key()` includes `useOwnHlsPlayer`/`hlsStreamUrl`, `webViewRef` published before `loadUrl`, fullscreen/lock state reset per session and cleared on renderer crash.
  - HUD ghost over detail: player destination moved OUT of `AnimatedContent` (`AplexPlayerDestination` in `AplexApp.kt`) so an exiting player can never paint its dock over the detail screen; removed forced-visible HUD clauses (`!webViewReady || !canControlTimeline`) that pinned the dock on screen.
  - NetMirror direct playback wired (was dead code): `/play/` → `/watch-tmdb/` token → `/api/embed-tmdb/` returns signed-proxy MP4s (direct CDN fallback), verified live 2026-12-28 for *The Apothecary Diaries* (tmdb 220542) and *Chibi Maruko-chan* (tmdb 57775); wired into detail, `/play/` episode targets, and `openPageStream`. NetMirror catalog fetches now use the tolerant client (redirects + cookies + 22s). Detail cache no longer poisons titles whose only stream was the detail URL.
  - HDHub: detail "Success" with only the fake watch-page server now heal-retries once instead of hanging the player; episode cap raised 120 → 2000 (111-episode seasons safe), `EpisodeItem.season` now populated, iframe servers numbered sequentially after filtering; added episode search ("Go to episode"), 100-block range pills, stable episode keys, and a "Download this episode" button on series detail pages.
  - Cloud: Worker JWKS unknown-`kid` always refetches (key-rotation sign-out fix); `schema.sql` gains the `neon_auth` DDL the Worker joins/inserts on every Firebase sign-in. **Not deployed from this environment** (wrangler/workerd unsupported on android-arm64 + no Neon creds here): deploy `cloud-backend/worker` and apply the `neon_auth` DDL on the live Neon DB from a PC.
- **Live checks 2026-12-28:** Worker `/health` 200 (`db:true`), `/api/config` 200 (remote changelog still `1.0.1` until DB update), `hdplay4u.net` 200, `netmirror.film` 200, NetMirror `embed-tmdb` verified for both screenshot titles. Physical device QA of the new APK not executed here.

## Previous Public Release & A–Z Audit (v1.0.2, code 46 — 27 Dec 2026)

- **Package / Version:** `com.aplex` · **`1.0.2`** (`versionCode = 46`) · `minSdk 24` · `targetSdk 37`
- **APK:** `Aplex.apk` (**3,997,635 bytes** / 4.00 MB decimal, 3.81 MiB)
- **SHA-256:** `2d51e9ef067ca56597cf339fba3fa5de2566432a3bbd1acc713fa37703673cc0`
- **Signature:** V2 + V3.0 verified; certificate SHA-256 `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32` (in-place upgrade over `v1.0.1` / `v1.0` / `v1.15.12+`)
- **Android unit tests:** **121 passed, 0 failed, 0 errors, 0 skipped** across 27 suites (`:app:testDebugUnitTest`)
- **Cloud Worker unit tests:** **8 passed, 0 failed, 0 skipped** (`node --test test/worker.test.mjs`)
- **Release lint:** **0 errors**, 191 warnings, 1 hint (`:app:lintRelease`, ran 27 Dec 2026 prior to the final `PlayerScreen.kt` `onRelease` fix; `lintVitalRelease` passed in final `:app:assembleRelease`)
- **What changed in v1.0.2 (build 46):**
  - Pure-black launch sequence: `AplexSplashScreen` wordmark wipe (`#000000`) → required native Google Sign-In gate (`AplexLoginScreen`, Firebase Auth + Credential Manager) → 3-page editorial `OnboardingScreen` with 900×900 dark WebP artworks (`76 KB` total) → app; notification permission gated on `cloudSignedIn && !showOnboarding`.
  - Pure `#000000` OLED canvas + neutral charcoal glass (`#141414` / `#1F1F1F`) with restored Aplex Amber/Gold (`#F59E0B`) primary accents and natural semantic icon colors (`AplexIconGreen`, `AplexIconBlue`, `AplexIconTeal`, `AplexIconPurple`, `AplexIconGold`, `AplexIconOrange`; `Delete account` and mature ratings stay crimson red).
  - Settings, Home & Help cleanup: removed `Appearance & Accessibility` card and redundant `Developer Support` row, centered all Settings & Help section headers, removed Help dialog top header bar and moved `×` to top-right of the **Aplex Cinema** card, renamed home shelf to **Aplex Picks For You**.
  - Audit fixes: gated `UpdatePromptDialog` strictly to signed-in + onboarding-complete + unlocked app state (`AplexApp.kt`); bumped `okhttp` `4.10.0` → **`4.12.0`**; suppressed deprecated `isStatusBarContrastEnforced` warning in `MainActivity.kt`; removed unused imports (`Intent`, `Uri`), unused strings (`settings_support_title`, `support_email`), dead `SettingsScreen` params, and stale comments in `Color.kt` / `AplexGlass.kt`.
  - Next-Episode / Server-Switch playback fix (`PlayerScreen.kt`): removed the racing `DisposableEffect(webViewInstanceKey, session.url, usesNativeVideo)` whose `onDispose` could destroy the newly mounted incoming `WebView`, moved teardown to `AndroidView` `onRelease` on both `VideoView` and `WebView` with identity checks (`=== released`), guarded `AplexPlayerBridge` / `onRenderProcessGone` callbacks against stale views, and added `autoPlayAfterAdvance` so advancing via countdown `0`, countdown `Play`, or HUD next-episode triggers autoplay cleanly instead of hanging on `"Connecting stream…"`.
  - Live endpoints verified `2026-12-27`: `aplex-api.aplex-cinema.workers.dev/health` (`HTTP 200`, `db: true`), `/api/config` (`HTTP 200`), `hdplay4u.net/` (`HTTP/2 200`).
  - Documented residuals: `PlayerScreen` keeps `MIXED_CONTENT_COMPATIBILITY_MODE` & fallback WebView third-party cookies for media CDN compatibility (`HdPlay4uDomBridge` stays strict `MIXED_CONTENT_NEVER_ALLOW`); live Worker `/api/config` remote changelog still holds `1.0.1` notes until next DB update; physical `adb` device QA was not executed here.

## Previous Public Release & A–Z Audit (v1.0.1, code 45 — refreshed 27 Dec 2026)

- **Package / Version:** `com.aplex` · **`1.0.1`** (`versionCode = 45`) · `minSdk 24` · `targetSdk 37`
- **APK:** `Aplex.apk` (**3,953,624 bytes** / 3.95 MB decimal, 3.77 MiB)
- **SHA-256:** `5ca8381a8c9a3bc87cc612c4445b7f1d4225689bc8ccd845603528b95c6156f8`
- **Signature:** V2 + V3.0 verified; certificate SHA-256 `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32` (in-place upgrade over `v1.0` / `v1.15.12+`)
- **Android unit tests:** **121 passed, 0 failed, 0 errors, 0 skipped** across 27 suites (`:app:testDebugUnitTest`)
- **Cloud Worker checks & unit tests:** **8 passed, 0 failed, 0 skipped** (`cd cloud-backend/worker && npm run check && npm test`)
- **Release lint:** **0 errors**, 187 warnings, 1 hint (`:app:lintRelease`)
- **Room schema v3:** `watchlist` & `history` verified with explicit `MIGRATION_1_2` and `MIGRATION_2_3` adding `addedAt`/`updatedAt` and `viewedAt`/`updatedAt` indexes (`3.json` exported cleanly via KSP; zero destructive fallback)
- **Firebase Auth + Credential Manager + Neon Linking (`AplexCloud.kt`, `AplexPreferences.kt`, `AplexDeepLink.kt`, `AndroidManifest.xml`, `AplexViewModel.kt`, `WatchlistAndSettingsScreens.kt`, `LegalScreen.kt`, `MoreScreens.kt`, `cloud-backend/schema.sql`, `cloud-backend/worker/src/index.mjs`):** Replaced browser/loopback Chrome Custom Tab OAuth with **native Android Credential Manager (`GetGoogleIdOption`) + Firebase Auth (`aplex-cinema-cloud`, Google-only provider)** so Google account selection renders natively with the Aplex brand icon; removed `aplex://auth` manifest filter, loopback HTTP server, and OAuth challenge state; Cloudflare Worker (`aplex-api`) verifies Firebase RS256 ID tokens against Google's JWKS and atomically links/resolves users in Neon Postgres (`aplex_auth_links` + `neon_auth."user"`), keeping legacy Neon Auth cookie compatibility; added live `1.0.1` changelog rows in Neon `aplex_changelog`.
- **User-Data Security & Code Cleanup Audit (26 Dec 2026):**
  - **Crash Log PII Redaction & Safe Sync Validation (`AplexCrashLogger.kt`, `SyncPolicy.kt`, `AplexPreferences.kt`, `AplexCloud.kt`, `AplexViewModel.kt`, `WatchlistAndSettingsScreens.kt`):** Added `AplexCrashLogger.sanitizeCrashReport()` redacting Bearer tokens, session cookies, Postgres URIs, emails, and query secret tokens before writing `last_crash.txt`; bounded SAF JSON backup reads/imports to `4 MB` with recognized-section verification; validated/sanitized restored cloud/backup `MediaItem` `detailUrl`/`posterUrl`/`backdropUrl`/`providerId`; added `isFinite()` guards against `NaN`/`Infinity` preferences; clamped LWW `remoteTs`/`addedAt`/`viewedAt` against future-clock tampering via `SyncPolicy.clampRemoteTimestampMs`; cached resume fractions once per `history` emission; and removed dead `isCloudSessionVolatile()`.
  - **WebView Isolation, Cleartext Header & Ad-Filter Hardening (`HdPlay4uDomBridge.kt`, `PlayerScreen.kt`, `HdPlay4uRepository.kt`, `AplexDownloader.kt`, `AplexAdBlocker.kt`):** Disabled third-party cookies on headless scraper WebViews and own-HLS player WebViews, disabled DB/geolocation/form history, stripped `Referer`/`Origin` headers on cleartext `http://` hops, aligned `AplexDownloader` user agent to `MOBILE_USER_AGENT`, and removed `.css`/`.woff`/`.woff2`/`.ttf` exemptions from `AplexAdBlocker.MEDIA_SAFE_EXTENSIONS`.
  - **Cloudflare Worker Sync Hardening (`cloud-backend/worker/src/index.mjs`, `worker.test.mjs`):** Added `safeSyncTimestamp` (`<= now + 300_000`) and per-row serialized size limits (`<= 16 KB` item payload, `<= 2 KB` setting value) on `POST /api/sync`, deployed live to `aplex-api` (`APP_ORIGIN`, `FIREBASE_PROJECT_ID`, secret `DATABASE_URL`, secret `NEON_AUTH_URL`), and verified live `/health`, `/api/config` (`1.0.1` changelog), unauth/bad-bearer `401`, and missing-client `403`.
- **Security, Downloader, Motion & Subtitle Hardening (26 Dec 2026):**
  - **DNS-rebinding & SSRF defense (`UrlGuard.kt`, `SafePublicDns.kt`, `PlaybackUrl.kt`, `UpdateChecker.kt`, `AplexAdBlocker.kt`):** Added pure-JDK `UrlGuard.isPrivateOrReservedAddress` (IPv4 + IPv4-mapped/compatible IPv6 + ULA + NAT64 + Teredo + 6to4 + ORCHID + discard + documentation ranges), `isAllowedGitHubApiUrl`, and `SafePublicDns : Dns` rejecting private or split public+private DNS responses across downloader, repository/DOM extractors, Coil, `UpdateChecker`, `AplexCloud`, and `PlayerScreen` (`SHARED_STREAM_CLIENT`); allowed narrow verified subtitle-asset cross-host redirects and synthetic `403`/`502` responses for blocked media/iframe loads (`never null`).
  - **Keystore, PIN KDF, Downloader Concurrency & Room/Sync Scaling (`AplexKeystoreCrypto.kt`, `AplexPreferences.kt`, `AplexDatabase.kt`, `AplexDownloader.kt`, `AplexCloud.kt`, `AplexViewModel.kt`):** Added fail-closed `encryptStrict` + volatile in-memory `cloud_session_cookie` fallback on Keystore errors, upgraded App Lock PIN derivation to `v3$` `PBKDF2WithHmacSHA256` (210,000 iterations with JCA fallback), gated `AplexDownloader` behind `Semaphore(2)` before foreground notification promotion, enforced `4 GB` cap / `512 MB` free-space checks at enqueue/retry and every `1 MB`, bounded streams (`32 MB` segment / `4 MB` text), truncated `.part` files cleanly with `FileChannel.truncate`, saved offline `.vtt` subtitle sidecars (`localSubtitlePath`), added `buildSyncBatches` (`<= 250` rows / `<= 512 KB`), split `HdPlay4uDomBridge` polling (`includeHtml = false`) vs final capture, and cached resume progress off composition (`resumeFractionCache`).
  - **Universal Subtitles (`WebViewHelpers.kt`, `PlayerScreen.kt`, `PlayerHudComponents.kt`, `SubtitleParser.kt`, `HlsPlaylistParser.kt`):** Added canonical `trackKey` (`sub:${groupId}:${id}:${lang}:${name}`) in `__aplexCueMap`, CEA-608/708 `NON_NATIVE_TEXT_TRACKS_FOUND`, same-origin `iframe` `findBestContext()` + `ensureComposeSubCss`, paused-seek cue timer + `seeking`/`seekTo`/`seekBy` resync, API 24+/28+ native `MediaPlayer` timed/subtitle listeners, auto-loaded offline VOD `.vtt` sidecars, bounded 4 MB UTF-8/UTF-16/Windows-1252 `SubtitleIndex` binary lookup with `X-TIMESTAMP-MAP` alignment, and cross-origin iframe bottom utility dock with manual subtitle clock & `±0.5s` offset.
  - **Zero-Recomposition Motion & Previews (`AplexGlass.kt`, `AplexMotionComponents.kt`, `OnboardingScreen.kt`, `DetailAndPlayerScreens.kt`, `HomeCatalogScreen.kt`, `DownloadsScreen.kt`, `UpdatePromptDialog.kt`):** Eliminated unintended `RepeatMode.Reverse` transitions across backdrop, loading orb, featured carousel, detail hero (`heroSettleZoom`), and onboarding (unified integer-harmonic `RepeatMode.Restart` draw/layer clocks read strictly inside `Canvas`/`graphicsLayer`/`drawBehind`/`drawWithContent`), added bounded `AplexSessionRevealRegistry` (`2048` cap) with screen-scoped `AplexRevealPreset` entrances, and added Compose `@Preview` composables.
  - **ProGuard & Cloud Backend (`app/proguard-rules.pro`, `cloud-backend/schema.sql`, `cloud-backend/worker/src/index.mjs`, `test/worker.test.mjs`):** Narrowed R8 keep rules (`AplexPlayerBridge` `@JavascriptInterface` + `AplexDatabase_Impl` + `FirebaseAuth` + `CredentialProviderPlayServicesImpl` verified in `seeds.txt`), added Postgres composite user/updated-at + `aplex_auth_links` indexes, `createWorker` export, `SESSION_TOKEN_RE` + Firebase JWKS verification, SHA-256 session cache purged in `finally`, `clampSinceTimestamp`, and atomic `pg_advisory_xact_lock` quota transactions for `/api/backup`, `/api/profiles`, and Firebase-Neon user resolution. Live Worker updated and verified `2026-12-26`; physical `adb` device QA was not executed here.
- **Live read-only audit (26 Dec 2026):** Worker `aplex-api` (`https://aplex-api.aplex-cinema.workers.dev`) `/health` `200` (`db: true`), `/api/config` `200` (live `1.0.1` changelog), `/api/sync` bad Bearer `401`, `/api/sign-out` missing `X-Aplex-Client` `403`.
- **Static security & hygiene audit:** SSL handlers both call `handler?.cancel()`; zero `TrustManager`/`HostnameVerifier` overrides; zero risky WebView flags; zero `MODE_WORLD_*` prefs; zero `TODO`/`FIXME`/`HACK`; zero empty `contentDescription=""`; `backup_rules.xml` & `data_extraction_rules.xml` exclude everything; `network_security_config.xml` cleartext off globally except `*.cloudfront.net`/`*.akamaized.net`; all loading states use branded `AplexLoadingOrb` (`CircularProgressIndicator` used only for determinate download progress); `RepeatMode.Restart` only on `AplexLoadingOrb` spin and `rememberShimmerBrush` (both obey `Reduce Motion`).
- **New fixes included in this refreshed v1.0.1 build:**
  - **All-Page GPU Animations, Dialog Fix & Tight Bottom Spacing (`AplexMotionComponents.kt`, `AplexBrandComponents.kt`, `AplexApp.kt`, `HomeCatalogScreen.kt`, `SearchScreen.kt`, `MoodDiscoverySection.kt`, `WatchlistAndSettingsScreens.kt`, `DownloadsScreen.kt`, `DetailAndPlayerScreens.kt`, `MoreScreens.kt`, `UpdatePromptDialog.kt`, `LegalScreen.kt`):** Added zero-recomposition `aplexCardEntrance()` and `aplexAnimatedDialogCard()` modifiers (all respecting `LocalAplexReduceMotion`, `initialAlpha = 0.28f` to prevent blank holes), poster fade-ins + shared shimmer loading clock on `AnimatedPosterCard`, bookmark `AnimatedContent` spring morph + animated bg/border/press scale, GPU `scaleX` progress bars, animated `ProviderChip`/`PaginationBar`/`BrowseTab`/filter/sort/season/quality/text-scale pills, `DownloadsScreen` press scale + poster fade + smooth progress, `HelpDialog` `AnimatedVisibility` FAQ accordion + rotating chevron, `AppLockScreen` spring PIN dots + wrong-PIN shake, directional tab/push screen transitions, fixed `UpdatePromptDialog`'s broken `AnimatedVisibility(visible = true)` entrance (+ `AnimatedContent` state morphs), and trimmed extra bottom space across all pages via shared `AplexFloatingNavContentBottomPadding = 88.dp` (`76dp` dock + `12dp` gap; `PaginationBar` `bottom = 0dp`; `Detail`/`HelpDialog` `bottom = 16dp`).
  - **Lossless Brand Logo & High-Quality Rendering (`drawable-nodpi/ic_aplex_brand.png`, `ic_launcher_foreground.xml`, `ic_launcher_background.xml`, `AplexBrandComponents.kt`, `MoreScreens.kt`, `WatchlistAndSettingsScreens.kt`, `OnboardingScreen.kt`):** Upgraded `ic_aplex_brand` from a 6,412-byte lossy 4:2:0 JPEG in `drawable/` (implicit `mdpi` upscaling) to a crisp `768×768` lossless RGB24 PNG in `drawable-nodpi/` with uniform `#0C1117` dark floor and Lanczos supersampling + subtle unsharp; enlarged adaptive foreground `66dp → 78dp` inside the safe zone and matched `#0C1117` background across adaptive icon & Onboarding orb; added `AplexBrandLogoImage` (`BitmapPainter` with `FilterQuality.High`) across all 5 screens; aligned `AplexTopBar` to `top = 0dp`, `bottom = 12dp` gap, `49dp` (+2%) orb, tighter `3dp` inner ring.
  - **Zero-Recomposition GPU Lag & Liquid Glass Fixes (`AplexMotionComponents.kt`, `HomeCatalogScreen.kt`, `SearchScreen.kt`, `DetailAndPlayerScreens.kt`, `MoreScreens.kt`, `DownloadsScreen.kt`):** Translated `FloatingBottomNavPill` active capsule with `graphicsLayer { translationX = ... }` (zero layout passes during tab switches), deferred `iconScale`, `aplexPressScale`, `AplexLoadingOrb`, and hero fade alphas to GPU draw/layer phases, replaced per-frame `rememberShimmerBrush()` allocations/recompositions with cached `rememberShimmerPhaseState()` + `Modifier.aplexShimmerFill(...)`, bounded `SearchScreen` suggestion thumbnails to `102×144px`, added `contentType` to `DownloadsScreen`, unified Discover selected pills on `aplexGlassPill(elevated = true, accent = true)`, and added subtle dark label shadow on the translucent footer pill for readability over bright posters.
  - **Default-OFF Subtitles & `subIdx` Track-Index Fix (`WebViewHelpers.kt`, `PlayerScreen.kt`, `OwnHlsPlayerHtmlTest.kt`):** Videos open with CC OFF (`window.__aplexSubDisabled = true`, `hls.subtitleTrack = -1`, `activeSub = -1`) until the user picks a track, and `setSubtitleTrack`/`syncNativeSubtitles` count only subtitle tracks (`subIdx`) skipping `metadata`/`chapters` tracks.
  - **4-Tier Box-Free Fixed-Size Subtitles (`WebViewHelpers.kt`, `PlayerScreen.kt`, `PlayerHudComponents.kt`, `OwnHlsPlayerHtmlTest.kt`):** Self-healing box-free subtitles: native `::cue` & `display-backdrop` styled transparently (`clamp(14px, 3.8vmin, 19px)`, crisp 4-way black `text-shadow`, zero black box) and kept visible in `showing` mode unless `AplexBridge.onCueText` delivers real non-empty cues (then `html.aplex-compose-subs` hides native duplicates cleanly), added a 4-tier cue capture engine (`tr.activeCues` + `tr.cues` timestamp scan defeating Chromium `'hidden'` empty-`activeCues` bugs + single-hooked `Hls.Events.CUES_PARSED` track-tagged buffer + JWPlayer/Video.js/Plyr/Shaka DOM caption fallback), 250ms live sync timer (`__aplexSubTimer`), `lastCueText` reset on track switch, and DPI-scaled `2.4dp` rounded black stroke behind pure white text (zero background box by default, exact bottom-center inside visible video frame).
  - **Translucent Glass Footer Pill & Seamless Aurora Bars (`AplexGlass.kt`, `AplexMotionComponents.kt`, `AplexApp.kt`):** Removed flat solid black status-bar/gesture-bar boxes and `1dp` divider so `AplexAmbientBackdrop` flows seamlessly edge-to-edge behind the status bar and gesture handle restored original translucent Liquid Glass `DockFillBrush` (`0.34f/0.42f/0.54f`) hovering directly over scrolling posters in `Box` overlay (`contentPadding.bottom = 118dp`, `120dp` Downloads, `.consumeWindowInsets(innerPadding)` double-inset fix). Solid `NavigationRail` and opaque `SnackbarHost` / `Offline` pill backing at `96dp`.
  - **55-File Code & JS Audit Cleanup:** Syntax-checked all embedded JS bundles with `node --check` (`ALL_JS_OK`), verified all 11 `data/local/*.kt` files (`OK`), replaced lone Kotlin `tier1Parsed!!` force-unwrap in `HdPlay4uRepository.kt:623`, and removed redundant `.toDouble()` warning in `OnboardingScreen.kt:2490`.
  - **Uniform Logo & Header Alignment (`SearchScreen.kt`, `WatchlistAndSettingsScreens.kt`, `DownloadsScreen.kt`):** Aligned `top = 0dp` + `4dp` top bar padding across Home, Discover, Watchlist, Settings, History, and Downloads (`y = 4dp`, 12dp higher). Refit `ic_aplex_splash_icon.png` to 58.2% diameter (radius 167.5px inside Android 12–16 192px safe zone, zero clipping) and unified `200dp` Android 7–11 splash sizing. Deferred aurora, hero/detail Ken Burns, and onboarding infinite animation reads to `graphicsLayer`/`Canvas` (`State<Float>`) + paused aurora behind `PlayerScreen` to eliminate 60–120Hz recomposition lag.
- **A–Z Completion Pass (build 45, local-first):** Always-dark enforcement (system light theme no longer flips the app; `BRAND_KIT.md` is the single source of truth for every color/button/text token), fingerprint unlock alongside the 4-digit PIN (platform `BiometricPrompt`, API 29+, opt-in in Settings → Privacy, `USE_BIOMETRIC`), Detail **Tags** chips (API `tags` → `MediaDetail.tags` → tap-to-search), trailer opens in YouTube via `ACTION_VIEW` (in-app embed dropped after on-device Error 153), smoother HLS buffering (60s / 120s max / 60MB, Auto-Max starts at the highest level), poster re-entry blink fix (session `PosterImageRegistry` so scrolled-back artwork renders instantly), `animateItem` placement animations on every poster grid/shelf, smooth tab-reselect scroll-to-top, Filter Catalog prev/next arrows, Liquid-Glass filter dialog, Downloads status morphs, compact above-dock toasts, and edge-to-edge `AplexAppShell` (zero-inset Scaffold + status-zone-only fade) across all pages. Hindi/Nepali localizations intentionally **not** added (user decision). Heavy-SDK items (ExoPlayer/Media3 player replacement, Chromecast, Android TV, SQLCipher, certificate pinning, WorkManager, multi-profile UI) remain out of scope and require a dedicated migration pass.
- **27 Dec 2026 UI fixes (same v1.0.1/code 45):** Detail trailer restored to the original below-Cast Trailer section (56dp glass play icon + "Watch trailer" text; tap opens YouTube via `ACTION_VIEW`; `detail_trailer_button` test tag preserved — a brief banner icon-button experiment was reverted the same day per user choice, banner button and its `offset` import removed); Discover browse-tab selected pill no longer scales 1.03× (the `LazyRow` viewport clipped its corner at the screen edge); Settings cards for Zero-Ad Shield and Hide Promotional Popups removed — both protections now always ON in `AplexPreferences` (initial flows and setters force `true`; player shield/promo-hide wiring unchanged); Settings rows for Export/Import local backup (JSON) removed (file launchers, params, and call-site wiring deleted; Cloud backup/sync unaffected). Re-audited 27 Dec 2026: Android unit tests **121 passed, 0 failed**; Cloud Worker `node --check` + **8/8 tests passed**; manifest permissions/exported components, network-security config, and hardcoded-secret scan clean; `lintVitalRelease` 0 errors in `assembleRelease` (one pre-existing deprecation warning in `MainActivity.kt`).
- **Previously included in v1.0.1:**
  - Real-poster download notifications (`192×192` upper-biased square crop, `LruCache`).
  - Background `AplexDownloadService` (`dataSync` Foreground Service + `WAKE_LOCK` + `isRunning` guard + notification `Cancel` action) so downloads stay alive when Aplex closes or is swiped away, plus `Range` & HLS segment `.part` resume (`segmentsTotal` match guard).
  - Automatic `AplexReleaseCheckService` (`JobScheduler`, ~3h, reboot-safe) + `Sync Now` / `LATEST` refresh hooks posting rich 16:9 `BigPictureStyle` real-artwork notifications (tap deep-links straight into title detail; silent baseline seed; respects Mature Filter; zero Settings toggle).
  - Centered `Filter Catalog` dialog with equal-width `HorizontalPager` sliders + tappable page dots; removed redundant storage banners/subtitles from `Downloads` & `Settings`; accurate active/saved count header.
  - `UpdateChecker` `releases/latest` `302 Location` redirect fallback when `api.github.com` hits `403`/`429` rate limits (strict host/path validation + APK signature check).
  - Updated `25 Dec 2026` Legal pages, `1.0.1` changelog, `README.md`, `PRD.md`, and `API.md`.

## Previous Public A–Z Audit (v1.0, code 43 — Fresh Public Release)

**Fresh public launch (`v1.0`, `versionCode = 43` so Android updates seamlessly over earlier `v1.15.x` builds). All 31 legacy public GitHub releases and tags (`v1.1.0`–`v1.15.17`) are removed at the user's explicit request and replaced by `v1.0`.**

### Fixes & Upgrades Built in v1.16.0
1. **Home Shelves Intermittent Visibility Fix (`HomeCatalogScreen.kt`, `AplexMotionComponents.kt`)**
   - Root cause 1: `Continue Watching` and `AI Picks For You` checked `currentPage == 1`, so the moment endless scroll appended page 2 (`1–59 of 863`), `currentPage` became `2` and the shelves vanished. Fixed to check `selectedProvider == OttProvider.LATEST` with `currentPage == 1 || range.startsWith("1–") || range.startsWith("1-")` plus stable grid keys (`home_cw_shelf`, `home_ai_shelf`).
   - Root cause 2: `AnimatedPosterCard` initialized `cardVisible = false` (`alpha = 0f`), leaving empty dark holes underneath the shelf headers during cold start / rapid recomposition. Cards now render immediately at `alpha = 1f`.
2. **Detail Missing Banner / Backdrop Fix (`HdPlay4uParser.kt`, `DetailAndPlayerScreens.kt`)**
   - Live API check on `Avengers: Doomsday *V3Cam` (`tt21357150`) showed TMDB backdrop `w780/tXNt66khUBZcusc22INKCeGRr4l.jpg` returns HTTP `200` (107 KB), and page HTML stored it under `"landscape"` rather than `"backdrop"`.
   - Expanded `JSON_BACKDROP_REGEX` to match `backdrop|backdrop_url|backdrop_path|landscape`, added backdrop extraction to `collectMediaItemsFromJson()`, added `twitter:image` fallback in `parseDetail()`, and optimized `/t/p/w1280/` → `/t/p/w780/`.
   - When any title genuinely lacks a wide backdrop or fails to load, `MediaDetailScreen` now renders a soft atmospheric blurred hero backdrop from `posterUrl` decoded at `48×32` (bilinear hardware blur + warm radial amber vignette + deep bottom scrim) instead of an empty dark rectangle.
3. **Splash Screen & Adaptive Monochrome Icon Fix (`res/drawable-nodpi/`, `res/drawable/`, `res/values*/themes.xml`, `res/mipmap-anydpi-v26/`)**
   - Generated a real circular-masked **`576×576` RGBA PNG** (`drawable-nodpi/ic_aplex_splash_icon.png`, exact `#FF0C1117` match to `@color/aplex_splash_bg`) directly from the authentic `ic_aplex_brand.jpg` artwork so Android 12–16 SplashScreen renders the exact original Aplex logo with zero distortion or clipping (replaced the temporary hand-drawn `ic_aplex_splash_vector.xml`).
   - Added a proper **Android 13+ monochrome themed vector icon** (`ic_aplex_monochrome.xml`) so themed launchers no longer turn the opaque JPEG into a solid square blob.
   - Wired `@drawable/splash_screen` to `values/themes.xml` and `values-night/themes.xml` for API 24–30 and cleaned `values-v31/themes.xml` and `values-night-v31/themes.xml` (`windowSplashScreenAnimationDuration = 220`).
4. **Official Mobile Download System (`HlsPlaylistParser.kt`, `AplexDownloader.kt`, `DetailAndPlayerScreens.kt`, `AplexViewModel.kt`, `AndroidManifest.xml`)**
   - Replaced `MediaDetailScreen`'s top-right Share icon with an **Official Download button** (`detail_download_button`) showing live circular progress or emerald completion check, opening `OfficialDownloadSheetContent`.
   - Direct video files (`.mp4`/`.mkv`/`.webm`/`.mov`) enqueue into Android's official **`DownloadManager`** (`Downloads/Aplex/`).
   - Unsealed HLS `.m3u8` / `/range/` VOD streams download via OkHttp (manual redirect check via `PlaybackUrl.isAllowedStreamRedirect`, optional RFC 8216 `AES-128` decryption, rejects DRM/`SAMPLE-AES` & live playlists honestly) directly to official **`MediaStore.Downloads` (`Download/Aplex/`)** on API 29+ (public `Downloads/Aplex/` on API 24–28) with real `NotificationCompat` progress/completion notifications.
   - Protected/sealed/embed-only servers fail honestly with a clear message instead of creating broken files. Added per-episode download buttons on series rows.
   - Added `POST_NOTIFICATIONS` (optional runtime prompt on API 33+) and `WRITE_EXTERNAL_STORAGE` (`maxSdkVersion="28"`).
5. **Redesigned Advanced Onboarding (`OnboardingScreen.kt`, `OnboardingTransformTest.kt`)**
   - Rebuilt as a 4-page swipeable 3D card deck (`HorizontalPager`) with perspective `rotationY`/`rotationZ`/scale/parallax depth transforms, tap-to-fan welcome cards, tap-to-flip stacked discover deck, living mini-player mockup card with animated seek bar & floating satellite cards, cinema spotlight + bokeh atmosphere, glass shimmer sweep, Back/Skip/tappable progress pills, animated consent card, and full `reduceMotion` / `amoledBlack` support.
6. **Settings Offline Catalog Sync Paged Slider (`WatchlistAndSettingsScreens.kt`, `ProviderSyncRowLayoutTest.kt`)**
   - Replaced the clipped `LazyRow` (`"Bollywo..."`) with an edge-to-edge `HorizontalPager` powered by `providerSyncStatusRowLayout(...)`: shows only exact complete uniform pills per line (4 balanced pages × 4 pills on 360–412dp phones, 3/page on narrow phones), tappable page dots, and auto-follow of the actively syncing provider.
7. **Core v1.16.0 Security, Player, Backend & Library Upgrades**
   - Keystore AES-256-GCM encryption for `cloud_session_cookie` (`AplexKeystoreCrypto.kt`), Screen Privacy (`FLAG_SECURE`), privacy-safe local crash log viewer (`AplexCrashLogger.kt`), Change PIN flow, SAF JSON local backup export/import, and launcher shortcuts (`shortcuts.xml`).
   - Player: swipe-to-seek, press-and-hold `2x` speed, PiP Play/Pause/±10s `RemoteAction` buttons, external `.srt`/`.vtt` loader (`SubtitleParser.kt`) + size/box styling, persisted speed/aspect & preferred audio/sub language, 3s server auto-failover, and 5s Next Episode countdown.
   - Backend & UI: 14/16 providers accelerated via `/api/search.php` JSON API (`LATEST` & `ALL` remain on HTML/DOM), `/api/config` remote changelog/flags/min-version wiring, History limit `200 → 1000`, Watchlist filter/sort/Clear All, per-item History remove + Undo snackbar, clickable Genre/Director chips, Series season filter tabs + watched progress, Discover multi-filter dialog, AMOLED pure black theme, `AplexLoadingOrb` respects `Reduce Motion`, and renamed `ic_aplex_brand.jpg` + deleted scratch `inter_detail.html`.
   - Deployed Worker (`cloud-backend/worker/src/index.mjs`, live version **15**, `16250857-8f3b-4acd-b10b-ec49f7465a21`, `2026-12-25T08:37:21Z`): removed `authBaseUrl` from `/api/config`, added `GET /api/devices`, `DELETE /api/devices/:id`, and `GET/POST /api/profiles` with a `MAX_PROFILES_PER_USER = 10` cap (HTTP `409`).
8. **Legal Pages & Documentation (`LegalScreen.kt`, `README.md`, `PRD.md`, `API.md`)**
   - Updated all 4 legal documents (`Privacy Policy`, `Terms of Use`, `DMCA`, `Disclaimer`) to **25 December 2026**, accurately covering Official Downloads, Keystore AES-256-GCM encryption, `POST_NOTIFICATIONS` / legacy API 24–28 storage permission, `FLAG_SECURE`, local crash log, local JSON backups, and `/api/config`. Removed literal markdown backticks from Compose `Text`.
   - Public launch version set to `versionName = "1.0"` with `versionCode = 43` so Android installs cleanly as an upgrade over `v1.15.x` without forcing uninstall.

### Live Read-Only Endpoint Check (25 Dec 2026)
- `https://hdplay4u.net/api/search.php?q=Avengers&per_page=3&page=1` → HTTP `200` (`engine: searchdb`).
- `https://image.tmdb.org/t/p/w780/tXNt66khUBZcusc22INKCeGRr4l.jpg` → HTTP `200` (`image/jpeg`, 107,925 bytes).
- `https://aplex-api.aplex-cinema.workers.dev/health` → HTTP `200` (`db: true`).
- `https://aplex-api.aplex-cinema.workers.dev/api/me` → HTTP `200` (`user: null`).
- `https://aplex-api.aplex-cinema.workers.dev/api/config` → HTTP `200`, `authBaseUrl` removed (keys: `apiVersion`, `changelog`, `config`, `flags`, `ok`, `serverTime`); security headers verified (`cache-control: no-store`, `referrer-policy: no-referrer`, `x-content-type-options: nosniff`, `x-frame-options: DENY`).
- `https://aplex-api.aplex-cinema.workers.dev/api/sync`, `/api/backup`, `/api/notifications`, `/api/devices`, `/api/profiles` → HTTP `401` (`Sign in required`).
- `DELETE /api/devices/test-id` & `POST /api/profiles` → HTTP `403` (`Client verification required`) without `X-Aplex-Client: android`, HTTP `401` with it.
- `OPTIONS /api/sync` CORS → `https://aplex.app` echoed; `https://evil.example.com` omitted.

### Verification (v1.0, code 43 — refreshed same-version publish #2)
- **Worker:** `npm run check` (`node --check src/index.mjs`) passed (includes `handleProfiles` max-10 cap; live Worker v15 unchanged and healthy).
- **Unit tests:** `:app:testDebugUnitTest` → **102 tests, 0 failures, 0 errors, 0 skipped**.
- **Lint:** `:app:lintRelease` → **0 errors, 176 warnings, 1 hint**.
- **Release build:** `:app:assembleRelease` succeeded (`minifyReleaseWithR8` + resource shrink).
- **APK:** `Aplex.apk` & `Aplex-local.apk` (`com.aplex`, `1.0`, code `43`), **3,138,637 bytes**, SHA-256 `e1d5b4e46cba08d5657c79c87b4fdefd5a8f997aed8daa597e27c1514959d281`.
- **Signature:** `apksigner verify --print-certs` verified v3.0; certificate SHA-256 `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32` (matches earlier installs).
- **Latest fixes in this same-version v1.0 refresh:**
  - **24-hour quiet Cloud Auto-Sync + Dock-Safe Toasts:** `CLOUD_AUTO_SYNC_TTL_MS = 24h`, routine auto-sync runs silently (manual Sync/Restore still confirms), and `SnackbarHost` + offline pill raised from `86–88dp` to `112dp` so nothing touches the floating dock.
  - **Onboarding (all 4 steps):** Removed all infinite repeating/restarting transitions (`rememberInfiniteTransition`, `RepeatMode.Restart` shimmer/orbit/seekbar, `while (true)` auto-flip) in favor of crisp one-shot settled entrances; fixed Page 1 (`Cinema`/`Pro Player` side-by-side below orb), Page 2 (opaque stacked cards, text only on front card), Page 3 (`Watchlist`/`Cloud Sync` above `Cinema Glass Player` with zero overlap), and Page 4 (settled rings + animated consent toggle).
  - **Private In-App Downloads & Dedicated `DownloadsScreen`:** Rewrote `AplexDownloader` to save direct and unsealed HLS VOD files privately inside `filesDir/downloads/` (removed `DownloadManager`/`MediaStore.Downloads` public storage and `WRITE_EXTERNAL_STORAGE` from manifest); built `DownloadsScreen` (posters, quality/subtitle badges, progress, in-app offline `file://` playback, Retry/Cancel/Delete/Clear All, total storage used) linked from `Settings` and `Detail` download sheet.
  - **Aplex-Branded Notifications & Launcher Shortcuts:** Added monochrome `ic_stat_aplex.xml` + brand `ic_aplex_brand` large icon via `AplexNotifications.kt` (no notification toggle in Settings; one-time Android 13+ `POST_NOTIFICATIONS` prompt post-onboarding), plus custom circular amber/obsidian `ic_shortcut_discover`, `ic_shortcut_watchlist`, and `ic_shortcut_history` icons in `res/xml/shortcuts.xml`.
  - **Player, Subtitles, Audio & Filter Pills:** Translucent Liquid Glass center Play/Pause orb, clean floating shadow subtitles with no background box by default (Compose + injected WebView `::cue` CSS), proportional `FIT` default (never persists `FILL` globally), clean WebView `volume = 1.0` lock + native `LoudnessEnhancer(400)` (+4 dB dialogue boost synced with mute), sleek uniform `32dp` horizontal stadium filter chips in Discover `Filter Catalog` & Watchlist, and updated `25 Dec 2026` legal pages (`filesDir/downloads/`, zero storage permission, 24h cloud sync) + `v1.0`-only changelog.
  - **A–Z Audit Check:** Zero insecure hardcoded `http://` URLs (all matches are scheme checks/XML namespaces), zero leftover `Downloads/Aplex` or `WRITE_EXTERNAL_STORAGE` references in `app/src/main/`, zero looping transitions in `OnboardingScreen.kt`, zero source/secret files tracked in public `Aplex-Cinema`, and `HdPlay4uParser.cleanRating()` / `qualityRank()` + `AplexAdBlocker` rules confirmed active.

### Still Pending / Requires External Action or Heavy New SDKs
- **Real device visual QA (`adb` unavailable here):** Install `Aplex.apk` / `Aplex-local.apk` on a phone to visually verify the real circular Splash Screen icon, monochrome themed icon, 4-page Onboarding card deck, `Continue Watching` across endless scroll, Detail ambient banner fallback, Official Download sheet & notifications, Settings paged provider slider, and portrait/landscape player dock.
- **Out of scope / requires heavy new dependencies or services:** Media3/ExoPlayer migration, Chromecast SDK, BiometricPrompt dependency, WorkManager background scheduler, SQLCipher, certificate pinning, Android TV Leanback, multi-profile UI, and Hindi/Nepali translations.

## Previous Local A–Z Audit (v1.15.21, code 42 — not published)

**This is a local review APK for user testing. No public release, git push, or live backend mutation was performed.**

### Fixes Implemented in v1.15.21
1. **Player Bottom Dock & Button Slider (`PlayerHudComponents.kt`, `PlayerScreen.kt`)**
   - Root cause of ugly tall circles/ovals: `GlassChipButton` applied `heightIn(min = 48.dp)` / `minimumInteractiveComponentSize()` directly to the visible `CircleShape` `Surface`, stretching short labels (`1x`, `EN`, `Fit`, `Sound`, `Lock`) into vertical eggs or bulky circles.
   - Root cause of clipped portrait buttons and landscape empty gap: a free-scrolling `LazyRow` let buttons clip half-off at the right edge in portrait (and under the old `>` arrow) and left dead space before `Lock` in landscape.
   - Fix: every dock button and server chip now renders a **uniform 34dp-tall elongated horizontal stadium pill** inside a transparent **48dp-tall touch target**. `playerControlRowLayout(...)` calculates the exact integer number of complete buttons per row edge-to-edge:
     - Portrait (~360–412dp): **4 complete elongated pills** per line edge-to-edge (63.75–76.75dp × 34dp, ratio 1.88–2.26:1), zero clipped buttons, clean horizontal paging with subtle pill indicator dots when `pageCount > 1`, plus a matching 48×34dp amber `Lock` pill.
     - Landscape (~760–839dp inner row): **all 10 actions + labeled 72×34dp `Lock` pill** fit edge-to-edge on 1 line with zero blank gap.
     - Active sleep timer now displays its compact countdown (`14:52`) in amber instead of static `"Sleep"`.
     - Added 8dp outer horizontal dock margin and adjusted seek-feedback bottom offset (`160dp` landscape / `148dp` portrait).
2. **Backend / Catalog / Parser / Fetcher (`HdPlay4uRepository.kt`, `HdPlay4uParser.kt`)**
   - Fixed `fetchSearchViaApi()` mirror fallback bug: `!it.startsWith("www.")` filtered out `https://www.hdplay4u.net` when `base` was `https://hdplay4u.net`. Changed to `!it.equals(baseHost, ignoreCase = true)`.
   - Hardened `resolveHlsQualities()` with a manual redirect-checked OkHttp client (`followRedirects(false)`, `PlaybackUrl.isAllowedStreamRedirect`, 5s/8s/10s timeouts) and `UrlGuard.isSafeHttpUrl` check on `masterUrl`.
   - Fixed `parseSearchApi()` dropping `quality`, `availableQualities`, `releaseDate`, `isSeries`, `totalSeasons`, and `totalEpisodes` from live `/api/search.php` responses.
   - Normalized trailing slashes in `resolvePosterUrl`, `resolveUrl`, and `parseSearchApi`; enforced `UrlGuard.isAllowedDetailUrl` on search `watch` URLs and `UrlGuard.isSafeHttpUrl` on `VIDEO_SRC_REGEX`, `RANGE_URL_REGEX`, and `IFRAME_REGEX` detail fallback streams.
   - Extracted `"landscape"` from `__PA_PLAY__` `item` JSON and removed dead `val similar = ...take(0)` code and unused `val base` local.
3. **Database, Deep Links, History & Pagination (`AplexDeepLink.kt`, `AplexViewModel.kt`)**
   - Aligned `AplexDeepLink.parseQuery()` item IDs to the same SHA-256 16-hex hash of `detailUrl` used by `HdPlay4uParser`/`HdPlay4uRepository` (fixes duplicate Watchlist/History rows and unmatched bookmark state when opening shared links).
   - Enriched existing Room `HistoryEntity` rows after `DetailResult.Success` (preserving original `viewedAt`).
   - Fixed `loadNextCatalogPage()` and `loadNextSearchPage()` `rangeLabel` math so short final pages never produce inverted totals (e.g., `"1–813 of 84"`).
4. **Ad Shield (`AplexAdBlocker.kt`, `PlayerScreen.kt`)**
   - Split `MEDIA_NAVIGATION_EXTENSIONS` (`.m3u8`, `.mpd`, `.mp4`, `.mkv`, `.webm`) from `MEDIA_SAFE_EXTENSIONS` so fonts/CSS aren't treated as navigable direct media.
   - Removed overly generic keywords (`"olympus"`, `"bonanza"`, `"aviator"`, `"scatter"`, `"it-sec"`) that could falsely block legitimate titles/hosts (*Olympus Has Fallen*, *The Aviator*), keeping real gambling brands/phrases intact.
5. **Icons, Animations, Reduce Motion & ProGuard**
   - Replaced repeated generic `Icons.Filled.Info` icons with semantic icons: `FormatQuote` (Tagline), `HighQuality` (Credits & Quality), `Groups` / `Person` (Cast & avatar fallback), `ErrorOutline` (Detail error), `CloudQueue` (Cloud backups), and `AutoMirrored.Filled.Help` (Help, FAQ & Changelog).
   - Replaced repeated `Movie` / `Public` icons with distinct semantic icons across all 16 `OttProviderStrip` chips and all 10 `BROWSE_COLLECTIONS` cards; removed contradictory `minimumInteractiveComponentSize()` from `ProviderChip`.
   - `AplexAmbientBackdrop`, `FeaturedHeroCarousel`, and `MediaDetailScreen` now skip allocating/ticking `rememberInfiniteTransition()` when `Reduce Motion` is enabled.
   - Removed duplicate `kotlinx.coroutines` and dead `exoplayer2` rules from `app/proguard-rules.pro`; removed unused `AplexLoadingPill` import in `HomeCatalogScreen.kt`.

### Live Read-Only Endpoint Audit (25 Dec 2026)
- **Catalog origin:** `https://hdplay4u.net/` → `200`, `https://www.hdplay4u.net/` → `200`.
- **All 16 `OttProvider` endpoints:** all 16 returned HTTP `200` (`?cat=latest`, `/`, `?tag=netflix`, `?tag=prime-video`, `?tag=jiohotstar`, `?tag=zee5`, `?industry=hollywood`, `?industry=bollywood`, `?industry=korean`, `?tag=south`, `?type=series`, `?type=movie`, `?lang=hi`, `?lang=en`, `?lang=ta`, `?lang=te`).
- **Search API:** `https://hdplay4u.net/api/search.php?q=batman&per_page=1&page=1` → `200`, `engine: "searchdb"`, `ok: true`; also accepts category filters (`?q=&tag=netflix&per_page=1&page=1` → `200`).
- **Cloud Worker:** `/health` → `200` (`db: true`), `/api/me` unauth → `200` (`user: null`), `/api/sync` unauth → `401` (`Sign in required`), Neon Auth `/get-session` → `200`.
- **GitHub Releases:** latest public release is `v1.15.17` (`Aplex.apk`, 2,904,022 bytes).
- **Secrets check:** `git ls-files` shows only `.env.example` and `local-signing.properties.example` (no keystores, passwords, or `wrangler.toml` tracked).

### Open / Pending Audit Findings (Action Not Taken Without Approval)
1. **LIVE WORKER DEPLOYMENT DRIFT (High):** Live `https://aplex-api.aplex-cinema.workers.dev/api/config` still returns `"authBaseUrl"` even though local `cloud-backend/worker/src/index.mjs` removed it in v1.15.12. Redeploying the Worker updates live hardening (`wrangler deploy` inside `cloud-backend/worker/`).
2. **Cloud session cookie storage (Medium):** `aplex_prefs` stores the Neon Auth session cookie unencrypted in app-private SharedPreferences (`allowBackup=false`, device transfer disabled). Android Keystore / encrypted storage remains a follow-up hardening item.
3. **Stale documentation & leftover root files (Low):** `README.md` still mentions the removed Home search bar (removed v1.15.6), removed `Genres, Languages, Years` Discover tabs (removed v1.15.8), and `≈ 2 MB` APK size (~2.92 MB actual). `inter_detail.html` (178 KB scratch HTML) sits in the repo root.
4. **Search API category optimization (Info):** `/api/search.php` supports `tag`, `industry`, `lang`, and `type` filters directly as JSON, which could eventually speed up category loading compared to the Tier-2 headless WebView DOM bridge (needs parity testing before switching).
5. **Minor code notes (Low):** `AplexPreferences.saveTitleGenres()` still uses comma-joined strings rather than JSON arrays; `AplexDatabase.observeHistory()` caps display at `LIMIT 200` while cloud sync pulls up to `1000`; `ic_aplex_foreground_1797988185363.jpg` uses a timestamped filename; no instrumented Room 1→2 migration test runs in this JVM-only environment.
6. **Device/Visual verification gap:** No Android device/emulator is attached (`adb`), so live visual inspection on phone portrait and landscape screens is pending user install of `Aplex-local.apk`.

### Verification (v1.15.21, code 42)
- **Worker:** `npm run check` (`node --check src/index.mjs`) passed.
- **Unit tests:** `:app:testDebugUnitTest` → **87 tests, 0 failures, 0 errors, 0 skipped** (includes new `playerControlRowLayout` portrait/landscape tests, `search.php` quality badge check, deep-link SHA-256 ID match check, and private-host fallback stream rejection check).
- **Lint:** `:app:lintRelease` → **0 errors, 149 warnings**.
- **Release build:** `:app:assembleRelease` succeeded.
- **Local APK:** `Aplex-local.apk` (`com.aplex`, `1.15.21`, code `42`), **2,920,419 bytes**, SHA-256 `ddda5fde1fd31039375b678d2408d875cf0b554fb0511d7a9849a9619c90e451`.
- **Signature:** `apksigner verify --print-certs` verified v3.0; certificate SHA-256 `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32` (matches v1.15.12–v1.15.20). Public `Aplex.apk` unchanged.

## Previous Local A–Z Audit (v1.15.20, code 41 — not published)

**This is a local review APK for user testing. No public release or backend
mutation was performed.**

- **Video and player UI:** portrait playback now defaults to Fit, preserving the
  source aspect ratio instead of stretching faces and scenery. Zoom performs a
  uniform center crop; Fill remains an explicit stretch option. Standalone and
  isolated WebView video default to `object-fit: contain`. The immersive player
  keeps one glass dock in portrait and landscape; every available action and
  server selector is in one horizontal row. Landscape actions spread across the
  dock instead of leaving a large blank gap; floating scroll arrows were removed
  so they cannot cover portrait buttons. Dock padding was reduced without
  increasing button-row height; Lock stays pinned at the row edge.
- **Catalog URL:** the normalized, HTTPS-only source is
  `https://hdplay4u.net`; the allowed origin returned HTTP 200 during this
  read-only audit. URL policy restricts catalog hosts and rejects credentials
  and local/private destinations.
- **Cloud API:** `https://aplex-api.aplex-cinema.workers.dev/health` returned
  HTTP 200 with `db: true`; public config returned API v1; unauthenticated
  `/api/sync` returned HTTP 401. No sync, backup, account or other mutating
  operation was called. Worker SQL is parameterized and scoped by authenticated
  user; mutation routes enforce client/origin checks.
- **Database:** local Room is schema v2 with an explicit 1→2 migration and no
  destructive fallback. Cloud schema is Neon Postgres; live health confirms the
  Worker can query it. Cloud session cookies are held in app-private
  SharedPreferences and app backup/transfer is disabled; Android app-layer
  encryption for that cookie remains a security-hardening follow-up.
- **Security/config:** Android cleartext is disabled except the documented
  CloudFront/Akamai media domains. Catalog, cloud, auth and update clients use
  HTTPS host/path checks; the cloud client disables redirects. No signing
  keystore or local-signing properties are tracked by Git.
- **Verification:** 85 JVM tests passed (0 failures/errors/skips);
  `:app:lintRelease` passed with 0 errors and 148 warnings; `:app:assembleRelease`
  succeeded; Worker `npm run check` passed. The remaining lint findings are
  warnings (mostly KTX/style/resource and dependency-freshness suggestions).
- **Local APK:** `Aplex-local.apk`, package `com.aplex`, version 1.15.20 (code
  41), 2,904,028 bytes; SHA-256
  `f2c1050b0d36311b65505ab9c5c3d7fe5f25977998586dfdc42a86369f786d0e`.
  `apksigner` verified v2+v3; certificate SHA-256
  `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`.
  Public `Aplex.apk` remains unchanged.
- **Visual limitation:** no Android device/emulator is connected, so this build
  has not had live portrait/landscape visual testing. The user should verify
  the local APK before deciding whether to publish.

## Published Follow-up Audit (v1.15.17, code 38)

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

## A-Z Audit Refresh — 2026-12-28 (v1.0.13, build 57)

Scope: full app (UI/player/ViewModel), API/backend/network, and data/downloads/security,
plus live probes against the real NetMirror backends for Naruto (TMDB 46260 / 4629).

### Naruto "only Japanese" — root causes verified live and fixed

- Detail "Audio & Languages" chips are site metadata (`<dl>` Audio list), not verified
  streams. Tapping a chip previously searched the catalog; it now sets the preferred
  audio language (with a selected/check state), which steers ranking + player audio.
- Live Smart catalog for Naruto S01E01: `ja 720p`, `Multi 1080p`, `Hindi 720/480p`,
  `Telugu 720/480p`. Grants for ja/Hindi/Telugu 720p resolve to the **identical**
  muxed HLS file (same segments; ffprobe shows 7 muxed AAC tracks:
  hin/tam/tel/mal/ben/eng/jpn, Hindi first). The old pipeline kept N duplicate copies
  of that one file labelled with single languages. Duplicate resolved URLs are now
  merged into one server carrying every language tag.
- VidRift master for Naruto is a true multi-audio HLS (`Japanese` DEFAULT + English subs),
  so hls.js sticks to Japanese unless told otherwise. The own-HLS page and both JS
  auto-pickers (`buildMaxQualityJs`, controller telemetry) now pick the preferred
  language first (alias-aware: hin/Hindi/Japanese/JAP…) and only fall back to the
  manifest-default language lock. The Kotlin one-shot latch now latches only on an
  actual match instead of burning the preference on the first partial telemetry.
- `probeAndRankNetMirrorStreams` silently dropped every probed-but-unverified candidate
  when any stream verified, including WebView-proxy MP4s (unverifiable from OkHttp by
  design) and preferred-language streams that merely timed out. They are now demoted
  after verified streams, never discarded. Master-playlist sniffing now reads the whole
  playlist (64KB cap, up to 12 audio renditions) instead of the first 2KB / 4 languages.
- Fan-out budgets were too tight for mobile data (Smart 4.8s, grants 3.2s, embed tail
  900ms) and routinely discarded the only multi-language source. Raised: Smart 9s,
  VidRift/FourK 5s, grants 5s, embed tail 2s/4.5s; Detail warmup join wait 5.5s → 12s.
- `openPlayer` re-ranks the expanded server list by the current preference (detail
  cache hits ranked under an older preference no longer force the wrong language),
  silent failover now tries preferred-language direct streams first, and player audio
  choices no longer duplicate one multi-tag server once per tag. Downloads
  (sheet + episode) also prefer a backup matching the preferred language.
- `PlaybackUrl.extractLanguageTags` no longer surfaces resolution tokens as languages
  (`"2160p 4K"` → no tags; `"2160p 4K · Hindi"` → Hindi). FourKHDHub's ingest `audio`
  field (`Multi`, …) now lands in the quality label so those streams participate in
  language ranking/selection.
- Detail server row now shows `+N sources · <languages>` from its hidden backups, so
  the single-row collapse is visible to the user. Cast columns widened (72→88dp,
  2-line centered names) to reduce truncation; NetMirror cast photos remain initials
  because the source page carries names only (no TMDB person API key in-app).

### API / backend (verified, no live regression found)

- C1 "git cannot rebuild" is by design: the public Aplex-Cinema repo is release-only
  (docs + APK); full source lives in the private backup repo. `.gitignore` whitelist
  retained deliberately; secrets/keystores stay ignored.
- C2 expired-URL cache: Smart grant tokens (60s) are never kept un-expanded; cached
  servers hold resolved CDN URLs whose signatures live far longer than the 30-minute
  detail TTL. No change needed; noted as verified.
- C3 single default backend host + www-heal: conditional risk only; heal logic probed
  and works. Mirror TLD probing deferred (would need an allow-list review).
- H5 WebView subresource fetches bypassing SafePublicDns is a known platform gap;
  main-frame/navigation and OkHttp paths are guarded. Left as documented residual risk.
- H7 NetMirror-tab search: merging already runs for Latest/Search page 1
  (`fetchNetMirrorMergePage`); provider-tab search stays HdPlay-first by design.
- Cloud worker: `node --check` clean, 11/11 worker tests pass. Android: 150/150 unit
  tests pass (3 new regression tests: resolution-as-language, FourK audio tag,
  own-HLS preferred-audio wiring).

### Data / downloads / security fixes in this build

- High: sign-out and account-delete now re-arm App Lock (`isAppLocked = appLockEnabled`)
  so a different account signing in cannot inherit the unlocked session/library.
- Biometric unlock now requires `biometricEnabled` at the ViewModel layer (not just UI),
  uses BIOMETRIC_STRONG only, is hidden during PIN lockout, and clears the PIN throttle
  on success. Disabling App Lock also clears the biometric preference.
- PIN hash + throttle writes now use `commit()` (survive process kill). History upserts
  merge-preserve rich fields so a sparse catalog item cannot regress an enriched row.
- Direct downloads: HTTPS→HTTP redirect downgrade blocked; 206 resumes validate
  `Content-Range` start == resume offset and final size == expected total.
- HLS downloads: every OkHttp call is registered for cancellation, the segment loop
  checks coroutine activity, and the resume checkpoint persists on every throttled
  progress update (process-kill no longer restarts from zero).
- Download index: evicting past the 100-record cap deletes the evicted record's files;
  a `.bak` of the last-good index is kept and used on load failure; completed records
  strip the query (signed tokens) from the persisted source URL.
- Foreground service: the `hasActiveDownloads && no notification` race now still calls
  `startForeground` with a placeholder (was `ForegroundServiceDidNotStartInTimeException`
  risk on Android 12+).

### Accepted / deferred

- Preferred-audio default stays Hindi (product default for the primary audience;
  Settings offers Hindi/English/Original/Auto and Detail chips can now set any language).
- Room/downloads remain unencrypted at rest (App Lock is a screen gate; backups are
  disabled). Cloud merge transactional rework and progress-key redesign remain
  medium-priority follow-ups; neither blocks playback.
- Public-repo source exclusion (above) is intentional.

### Follow-up fix — Chibi Maruko-chan (TMDB 57775) "Japanese only" (v1.0.14, build 58)

Live-verified 2026-12-28: Maruko has NO Hindi anywhere — detail Audio = Japanese,
English; Smart = English 480/360p progressive (bcdnt.hakunaymatata.com MP4s, verified
live: 206 only with NO Referer, 429 with any Referer) + Spanish 720/480p adaptive;
VidRift = Japanese-only 1080p; FourKHDHub = no stream.

Why the player offered only Japanese:
1. Smart catalog/grant calls rode the 4.5s probe client — one slow first connection
   on mobile data discarded the entire Smart catalog. Catalog/grant/embed calls now
   use a dedicated 11s-call-timeout client, and the catalog fetch retries once.
2. Probe ranking dropped every unverified non-preferred candidate forever. A probe
   timeout on the English bcdnt MP4s therefore erased English (and Spanish) from the
   session and from the player's synthesized audio choices. All unverified candidates
   are now kept after verified ones (tail order only), never discarded.
3. Preference-overwrite trap: tapping the already-playing language in the player menu
   saved it as the global preference (e.g. Japanese stuck forever, then shown checked
   on Detail). Already-selected picks no longer persist; only real changes do.
4. Missing-preferred fallback: ranking now has an English second tier — when the
   preferred language (default Hindi) does not exist on a title, English beats a
   higher-resolution Japanese stream instead of silently playing Japanese. An explicit
   Japanese preference (Detail chip/Settings) still wins via tier 1.
- Server-row blink fix: the Stage-1 placeholder row ("Aplex · HD", page URL) is
  replaced by the resolved direct row after warmup. The LazyColumn item key and the
  card-entrance key were url-based, so the replacement was a brand-new item whose
  entrance animation replayed (visible blink), and the "+N sources" subtitle line
  appearing after warmup grew the row and pushed Episodes down. Item key is now
  position-based, entrance key is displayName-based, and the subtitle slot is a
  fixed 16dp box always reserved — same row, same height, no replay, no jump.
- Original/Auto completion (v1.0.14): all three JS audio pickers now resolve
  Original/Auto to the manifest DEFAULT/AUTOSELECT rendition explicitly, and the
  English second-tier fallback is disabled when the preference is Original/Auto
  (it must not override the original track). Hindi = tier-1 preference match in
  ranking + JS hin/Hindi track match + server-switch choices; English = same
  tier-1 path plus tier-2 fallback when Hindi is absent on a title. Native
  (MP4/MKV) playback applies the same ISO-code preference via MediaPlayer tracks.
- Detective Conan (TMDB 30983) follow-up (v1.0.15, build 59): detail Audio lists
  Hindi among 8 languages; Smart has Hindi 1080p/480p + English 1080/720/480/360p
  progressive (bcdnt MP4s, live-verified 206 with no Referer) and ja/Japanese
  adaptive. With the preference stuck on Japanese, tier-1 ranking correctly plays
  Japanese first — but Hindi/English must remain selectable. Remaining drops were
  budget-driven (none of them language logic): Smart fan-out 9s→14s, per-grant
  5s→8s, probe 3.5s→5s, warmup join 12s→15s, so a slow mobile-data grant/probe
  can no longer erase a language from the session. The dock audio chip now shows
  a choice count (e.g. "JAP·3") so multi-language titles never look single-language.
  FourKHDHub streams (incl. Pixeldrain MKV "Multi") keep their ingest audio tag in
  the quality label, stay in the session as direct servers, and play through the
  native MP4/MKV path with ISO-track preference selection.
- A-Z re-scan sweep (v1.0.16, build 60): Smart picked streams capped 18→12 so the
  probe budget (first 18 candidates) no longer consists solely of Smart grants —
  VidRift/FourK/Embed candidates are probed too. NetMirror resolve now has a 25s
  overall deadline (no minutes-long hangs on episode taps). Player: failed-server
  set keyed by title+episode (no cross-episode leak; manual retry possible),
  failover uses one auto-failover source, intercept config published via SideEffect,
  Back closes HUD menus before exiting, subtitle "Off" no longer clears the global
  subtitle preference, native player auto-selects the preferred subtitle track.
  Navigation: leaving the player cancels detail warmup work; offline playback
  clears stale detailState so Back never lands on an unrelated detail page;
  Legal/Help overlays now handle system Back themselves. Preferred audio language
  now roams via cloud settings sync (preferred_audio_lang, LWW). Data hardening:
  malformed JSON list fields fall back to comma-split instead of erasing the list
  (DB + title genres); release-check fetcher is Wi-Fi-only by default; cloud
  session cookie writes use commit(); crash logger redacts generic token/session/
  auth cookies (without swallowing URL query params) and writes atomically;
  release notifier records seen-ids only after a successful post. Touch targets:
  genre/tag/director chips taller, episode download button 36→44dp.
- Server row label: removed the "+N sources · …" subtitle line entirely (it also
  surfaced pseudo-tags like HDCAM) and centered the server name in the row
  (horizontal + vertical) per user request; single-line row stays stable across
  the placeholder→direct swap.
- Cast photos (real images, "Complete app In Image Aana Chaye Real"): NetMirror
  pages carry names only (verified live on Your Name: Starring is plain text, no
  person images anywhere in the page; TMDB API needs a key the app does not have).
  Detail now resolves blank cast photoUrls from Wikipedia REST summary thumbnails
  (fast path) → Wikidata search → P18 image claim → Commons MD5 thumb, live-verified
  for Ryunosuke Kamiki. Parallel (≤10 members), 4.5s overall budget, name-keyed
  cache (misses cached too), failures silently keep initials. A descriptive
  User-Agent interceptor is added so Wikimedia does not 403 the requests.
- FourKHDHub live re-verified (Your Name movie-372058): 720p MKV "Hindi+English"
  on Pixeldrain; range GET returns 206 video/matroska with and without Referer,
  so the native MP4/MKV player path (ISO-track preference selection) plays it.
- CRITICAL fix (v1.0.17, build 61): v1.0.16 crash on player open —
  `VerifyError: Verifier rejected class wc2... register v6 has type Reference:
  p01 but expected Integer`. Mapping file proved wc2 = PlayerScreenKt, method a =
  the PlayerScreen composable. Cause: R8 optimization passes corrupted that huge
  method's bytecode. Fixed with `-dontoptimize` in proguard-rules.pro (shrinking +
  obfuscation retained; APK 4.0→5.2MB). Verified by decompiling BOTH APKs with jadx:
  v1.0.16 wc2.java collapses to 17KB with the giant method body un-decompilable,
  while v1.0.17 gg4.java (same class) decompiles fully (277KB, method body present).
  All previously shipped features (cast photos, languages, blink fix, downloads)
  are included unchanged in this build.
- Full-page scan (v1.0.18, build 62): every destination audited for
  loading/empty/error states — Home (hero, shelves, grid skeleton, empty+retry),
  Discover (categories grid + Trending/Top Rated from browse pool), Search
  (idle/hints/results/empty/error), Watchlist+History (loading card, rich empty
  with Explore CTA), Settings (cloud dialogs, fetcher status, cache), Downloads
  (filter empty state with guidance), Detail, Player, Login, Onboarding.
  Live provider data re-verified: hdplay4u search API (tag feeds return items
  with poster+backdrop) and NetMirror browse (TMDB w780 artwork) both healthy.
  Fix applied: Discover Trending/Top Rated now show shimmer skeletons while the
  browse pool loads (browsePoolLoading) instead of the misleading "feed empty"
  card, and refreshBrowsePool no longer wipes a populated pool with an empty
  snapshot merge. Poster cards gain a "Tap to retry" affordance on image error
  instead of a dead broken-image icon. No missing-icon placeholders remain:
  every image surface (hero, cards, detail, cast, downloads, player backdrop)
  has a shimmer/loading/error treatment.
- Wrong-data sweep (v1.0.19, build 63): all 84 providers verified live against
  both backends (hdplay4u search-API tags/industry/lang/type + NetMirror browse
  slugs; catalog counts and artwork agree). Fixed the real data mismatches:
  1) Language representation was inconsistent — HdPlay items carried 2-letter
     codes (EN/HI/TA) while NetMirror carried names (English/Hindi/Tamil), so
     cards, Detail chips and player matching disagreed. All parsers now emit
     canonical names via LANG_CODE_TO_NAME (extractLanguagesFromJson, PA_PLAY
     languages, final detail merge, NetMirror fallback canonicalization);
     codes remain accepted as input.
  2) Quality badges rendered non-resolution source labels (HDCAM/CAM) as if
     they were resolutions. normalizeDetailQuality now returns null for
     anything without a real resolution height.
  Backend truth noted (not app bugs): `cat=latest` and bare search return 0 —
  Latest correctly uses the HTML canonical + NetMirror /new-releases merge;
  the hdplay4u "industry=hollywood" feed is the backend's own tagging.
- Wrong-text sweep (v1.0.20, build 64): every hardcoded UI string audited.
  Fixed: site slang language tokens now render as proper names everywhere
  (Ptbr -> Portuguese, Esla -> Spanish in PlaybackUrl.extractLanguageTags, so
  Detail chips/cards/player never show "Ptbr"); offline/error status messages
  standardized to full form ("You are offline", "Could not check for updates",
  "Could not refresh/read/open…") in ViewModel, PlayerScreen and strings.xml;
  footer "Developed by-" stray dash removed; search placeholder spelled out
  ("Search by title, year, IMDb, TMDB, genre or language…"). No TODO/FIXME or
  lorem-ipsum placeholder text remains in user-facing strings; intentional
  uppercase display labels (FEATURED hero tag, APLEX splash wordmark) kept.
- Backend A-Z sweep (v1.0.20, build 64, includes the wrong-text sweep above):
  * Catalog backends live-verified for all 84 providers: hdplay4u search-API
    feeds (tags/industry/lang/type) return real items with counts matching the
    UI; NetMirror browse slugs (13 sampled + pagination) all 200 with cards.
    `cat=latest` and bare search correctly return 0 — Latest uses the HTML
    canonical + /new-releases merge by design.
  * BUG FIXED: searching from a NetMirror tab (Anime + every browse category)
    previously queried hdplay4u, which has ~no anime (q=naruto -> 0 live), so
    Anime search returned nothing. fetchCatalogInternal now routes
    netMirrorPath providers to NetMirror /search first (single-page), falling
    back to the API search only on transport error.
  * Cloud gateway live-verified: /health 200 {db:true}, /api/config 200 with
    flags/changelog, unknown routes 404. executeAuthedJson now retries once
    on transient 5xx/network failures before surfacing an error.
  * Update checker verified correct: strict-greater version comparison (no
    downgrade prompts), GitHub release v1.0.2/Aplex.apk asset present; the
    already-fixed R8 -dontoptimize remains in force and DEX was re-verified.
- Dual-backend live re-verification (netmirror.film + hdplay4u.net, v1.0.20):
  hdplay4u.net 200 in ~0.3s (search API + HTML canonical both serve real
  catalogs); www.hdplay4u.net 301s to the same site and is the only heal
  candidate needed (hdplay4u.com returns 521 and .io is unreachable — correctly
  NOT in the mirror list; mirrorCandidates only toggles www). netmirror.film
  200 in ~0.4s across browse/search/new-releases/pagination; www 301s to apex;
  netmirror.hair is dead (000) and correctly unused — NetMirrorParser.BASE_URL
  stays pinned to https://netmirror.film. All NetMirror API surfaces probed
  live: smart catalog, native provider-home (822KB), fourkhdhub resolve,
  search — all 200.
- Consolidation (v1.0.21, build 65): ships every deferred fix from the code-only
  passes — wrong-data canonical languages + HDCAM badge drop, API gateway retry +
  NetMirror-tab search routing, wrong-text standardization (Ptbr/Esla names,
  offline/error messages), backend cast-photo coverage on the sync path, fetcher
  job cancel-on-disable, functional Sci-Fi filter slug (science-fiction),
  Downloads animateItem placement, player/Downloads 48dp touch targets, and the
  R8 -dontoptimize safety (DEX re-verified with jadx after build).
- Image quality fix (v1.0.21, build 65): catalogs ship w342 posters
  (poster_sm/data-poster) and w1280 backdrops; cards/hero/detail rendered the
  w342 poster stretched (pixelated) and paid full w1280 for backdrops.
  normalizePosterUrl() maps any TMDB poster to w500 and
  normalizeBackdropUrl() maps any backdrop to w780, applied in
  HdPlay4uParser.resolvePosterUrl and both NetMirror catalog parsers
  (browse HTML + native provider-home). Non-TMDB URLs pass through untouched.
  Cast portrait sizes normalize the same way via resolvePosterUrl.
- Backend stall hardening (v1.0.21, build 65): live probes showed the Smart
  catalog endpoint occasionally stalls past client timeouts (even for valid
  TMDB ids) and provider-home (822KB) stalls on slow links. netMirrorGetFast /
  netMirrorPostJson now retry once with a short pause; provider-home has a
  20s overall deadline; NetMirror resolve deadline 25s -> 32s. All 65 browse
  slugs live-verified (200 + cards). Full-screen UI pass: hero loading height
  now matches the loaded hero (200dp, no jump), Watchlist empty-filter text
  covers All/Movie/Series, Downloads/Watchlist/Mood/Search/Filter pills have
  48dp touch heights (visual pill unchanged), poster/backdrop sizes normalized
  (w500/w780), slider/grid/section components unified, pager resets+dotes.
  DEX re-verified with jadx (PlayerScreen mg4 valid, 277KB). 151 unit tests pass.
- Player full-bleed fix (v1.0.21): FIT now uses a uniform cover crop in both
  engines (native VideoView graphicsLayer zoom + WebView object-fit: cover),
  removing the top/bottom letterbox gaps without stretching faces; Fill is
  uniform crop only (never non-uniform stretch). Bottom dock was already
  BottomCenter with symmetric 14dp margins — the apparent right shift in
  screenshots is gallery cropping, not app layout. OwnHlsPlayerHtmlTest
  expectations updated contain -> cover. 151 tests pass; DEX jadx-verified valid.
- Player ratio correction (v1.0.22, build 66): revert FIT from cover-crop back
  to contain in both engines (native VideoView scale 1f + WebView object-fit
  contain) so portrait/vertical videos show whole without aggressive crop or
  stretch; ZOOM/FILL remain uniform cover crop. Aspect mode now resets per
  stream (session.url + instance key) so a Zoom choice never leaks into the
  next server/episode. OwnHlsPlayerHtmlTest expectations restored to contain.
- Settings quality slider + centered legal card (v1.0.23, build 67): Default
  Quality is now a HorizontalPager slider — one perfect screen shows as many
  equal-width pills as fit (4 on phones, fewer on narrow), the rest on the
  next page with 48dp dot navigation; selected quality auto-pages into view.
  Help screen "Legal & Credits" card content is now centered (title, body and
  support line). Player ratio fix from build 66 retained.
- History remove (X) button alignment (v1.0.23): the remove circle was offset
  28dp down / 26dp, misaligned with the bookmark button. It now mirrors the
  poster-card bookmark exactly (48dp hit area, 6dp padding, 28dp circle,
  centered icon) on the TopEnd corner — both buttons share one top line.
- Detail speed/metadata, Settings Google Profile header, Doraemon audio fix,
  strict 3-language setup & A-Z full-stack pass (v1.0.27, build 71):
  * Strict 3-language audio contract (`Hindi` default first -> `English` ->
    `Original`) unified across `PlaybackUrl`, `AplexPreferences` (auto-heals
    legacy `"japanese"` / `""` to `"hindi"`), `NetMirrorParser`,
    `HdPlay4uRepository`, `AplexViewModel`, Settings `Default Audio Language`
    (removed `Auto`), Detail `Audio & Languages`, and Player HUD (`Hindi·3` /
    `EN·3` / `ORI·3`).
  * Doraemon S01E01 root-cause fix (live-verified `mdhd` = `eng` on the `22:30`
    Hindi MP4): `resolvePlayerAudioChoices` trusts single-stream server
    language over mislabeled single-track container tags, canonicalizes ISO
    codes (`eng`/`hin`/`jpn`), prevents duplicate URLs, drops unplayable
    metadata-only rows on direct streams, and auto-resumes at the current
    timestamp when switching audio/quality servers.
  * Detail page metadata & cast photos: added Stage-1 `detailMetaCache`,
    disk-backed 4-source live-streaming cast-photo resolver (Wikipedia ->
    TVmaze -> AniList -> Wikidata), rich NetMirror metadata (Director,
    Duration, Seasons, `ALL` cert, Score, Genres, episode stills/runtime), and
    `TrailerPlayerDialog` cutout/navigation-bar padding.
  * Settings expandable Google Profile header: real Google profile photo +
    display name + email/sync subtitle; tap expands all 8 cloud rows.
  * Cloud profile deletion: added `DELETE /api/profiles/:id` in
    `cloud-backend/worker/src/index.mjs` (+ test), `AplexCloud.deleteProfile`,
    `AplexViewModel.cloudDeleteProfile`, and delete icon button in Settings
    (note: Cloudflare Worker requires deployment from a PC since `wrangler` is
    unsupported on `android-arm64`).
  * A-Z hygiene: aligned `aplexLangGroupCtrl`, cleared stale
    `"Connecting stream…"` snackbar on `openPlayer`, fixed `playNextEpisode`
    resume URL & language refresh, cleared stale cloud lists on Delete account,
    and removed unused `finalFile` in `AplexDownloader`.
  * Verified: Cloud Worker `12/12` pass, Android unit tests `166/166` pass,
    `lintRelease` `0` errors (`202` warnings, `1` hint), `apksigner` V2+V3
    (`61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`),
    R8 `-dontoptimize` kept intact.
- 120 fps lag fix, branded loading/icon polish & Settings/Help cleanup
  (v1.0.28, build 72):
  * High refresh rate: `MainActivity.enableHighRefreshRate()` selects the
    highest supported `Display.Mode` refresh rate (`90/120/144 Hz`) at the
    device's native resolution.
  * Idle 120Hz Choreographer churn killed: gated `rememberShimmerPhaseState`
    with `active` across Home, Search, Detail, Watchlist, and History so
    `rememberInfiniteTransition` stops ticking when loaded/idle; removed
    per-item infinite `AplexLoadingOrb` loops in `FeaturedHeroCarousel` (x2),
    Detail Cast row, Detail `EpisodeRow` thumbnails, Search suggestions, and
    Downloads thumbnails; removed duplicate root `uiState` collector in
    `AplexApp.kt`; added `contentType` recycling across Home, Detail, and
    History lazy grids/rows.
  * Missing icons & branded progress ring: replaced plain Material
    `CircularProgressIndicator` in Detail Hero Download button with a custom
    determinate amber `Canvas` ring; added icons to `Saved Titles` (Watchlist)
    and `All History` (History).
  * Settings & Help cleanup per user screenshots: removed `Default Audio
    Language` picker from Settings (Hindi remains automatic default; switch
    `Hindi · English · Original` on Detail/Player), removed `Cloud profiles`
    row & dialog branch (Google ID name/photo stay in header), combined
    `Playback & Data - Default Quality` into a single centered header line
    (`maxLines = 1`), centered all Cloud dialogs (`Notifications`,
    `Cloud backups`, `Active devices`, `Delete account`) including `Back up now`
    and action buttons, and removed the `What's New` changelog section from
    `HelpDialog`.
- Full 62-file audit & all-fixes release verification (v1.0.28, build 72,
  30 Dec 2026):
  * Core/Local/Services: atomic `AplexDownloader` enqueue/quota/resume guards,
    `attemptId` ownership, HTTP 206 `Content-Range` check, AES-128
    `initSegmentKey` + `hasByteRange`, suspend-safe `.vtt` cleanup,
    `wifiOnly` release-check scheduling, notification return flags, UTF-8
    boundary-safe crash log truncation, thread-safe `AplexPreferences`.
  * Parsers/Remote/Cloud: strictly 3 core audio choices (`Hindi`, `English`,
    `Original`), `PlaybackUrl.isKnownLanguageLabel` + expanded
    `LANG_ALIAS_GROUPS` (blocks `Trailer`/`Video`/`The`/`Multi`/`Auto`),
    `(Original)` dedup preservation, `paIdentityMismatch` clearing stale
    metadata/streams, `w500` posters / `w780` backdrops, scoped Wikimedia UA,
    cookie jar expiry/match/HTTPS checks, `AplexAdBlocker` heuristics +
    Telegram gating, `HlsPlaylistParser` anchored `BANDWIDTH_REGEX`,
    `SmartSearchCorrector` 2-letter word safety, `AplexTasteAi` stopwords,
    `SubtitleParser` exact header checks, `UpdateChecker` case-insensitive
    `v`/`V` tags, and Worker JSON depth cap (`>32` → `400`), multi-token
    account-delete cache purge, and 15s unknown-`kid` JWKS cooldown.
  * ViewModel/Player/Detail/UI: fixed NetMirror `__aplexCtrl`/quality
    injection, long-press `2x` speed release, `AtomicLong` CAS in
    `AplexPlayerBridge`, `AudioFocus` duck/transient/gain, `ON_STOP` pause
    outside PiP, video-aspect clamped PiP `Rational`,
    `reloadPreservingPosition()` & `switchServerPreservingState()`,
    `TrailerPlayerDialog` leak/fullscreen fix, per-episode download state,
    `UpdatePromptDialog` error/cancel/scroll, filter-only `"Clear Filters"`,
    48dp touch targets & TalkBack semantics, App Lock confirm PIN/reveal/focus,
    `rememberSaveable` filters & lockout deadline, updated FAQ/Legal text.
  * Verified: Cloud Worker `15/15` pass, Android unit tests `172/172` pass
    (0 failures, 0 errors, 0 skipped), `lintRelease` `0` errors (`200`
    warnings, `0` hints), `assembleRelease` R8 (`-dontoptimize` retained),
    `apksigner` V3.0 SHA-256
    `61963165291410aef12f831c20fcd75169db8ac7d11ffc1d11bbfd305786de32`,
    APK SHA-256
    `7e6ab9d2d05e2888a842871995a21e6508b63b757f50f5a75d9537dc23a3439b`
    (`5,470,162` bytes).
  * Note: Cloud Worker changes live locally and require `wrangler deploy`
    from a PC (unsupported on `android-arm64`).
