# Aplex Cinema — External Services & API Overview

> This is a **release-only repository** — no Android or backend source code is included here. This document summarizes public service endpoints used by `Aplex.apk` **v1.0.13** (build `57`).

## Catalog & Media

- **Default catalog origin:** `https://hdplay4u.net` (HTTPS enforced; mirror fallback supported)
- **Search & accelerated categories:** `/api/search.php` (hdplay4u provider/filter feeds use fast JSON responses; `Latest` and `All` use page parsing)
- **Brand tabs:** `Netflix`, `Prime Video`, `JioHotstar`, `ZEE5`, `SonyLIV`, `MX Player`, `Crunchyroll` merge both backends on page 1 — the hdplay4u `tag` feed (`netflix`, `prime-video`, `jiohotstar`, `zee5`, `sonyliv`, `mx-player`, `crunchyroll`) interleaved with the NetMirror native app catalogue (`/api/native/provider-home?id=Netflix|PrimeVideo|JioHotstar|Zee5|SonyLIV|MX|Crunchyroll`, hero + rails flattened), deduped by title so no name appears twice (e.g. Crunchyroll: 1 HdPlay title + 118 NetMirror titles); brand icons are the real logos from the NetMirror app branding assets
- **NetMirror categories:** `Anime` plus all 65 `/browse/` categories A–Z are served by `https://netmirror.film/browse/<slug>/` (server-rendered HTML, `?page=N` pagination); category slider icons are the real TMDB category images from `https://netmirror.film/browse/`; details resolve from `/watch/...` pages; playback resolves direct streams first — NetMirror native `/api/native/resolve?provider=fourkhdhub&id=movie|tv-<tmdbId>` (presigned files) and the aoneroom subject/download API with decoy entries filtered out (resolution 0 / `/other/` paths) — so NetMirror titles play in the app's own player like HdPlay titles, with the site's `/play/...` embed page (shield/focus isolation skipped) only as fallback
- **Same-name category merges:** `Hollywood`, `Bollywood`, `K-Drama`, `South Indian`, `Web Series`, `Movies`, `Hindi`, `English`, `Tamil`, `Telugu` tabs merge their NetMirror twin browse feed (e.g. `korean-dramas`, `telugu-movies`) into the same tab, deduped by normalized name (singularized, bracket variants stripped); the twin NetMirror tabs are hidden from the slider/Discover so every name appears exactly once
- **Merged Latest & Search:** page 1 of `Latest` merges the hdplay4u latest feed with NetMirror `/new-releases/`, and Search merges hdplay4u `/api/search.php` results with NetMirror `/search?q=...` results; same-name titles from both backends are deduped (bracketed variants like `[Hindi]` count as the same name), so no title appears twice. Later pages continue on the primary backend pagination
- **Images:** TMDB poster and backdrop CDN (`w780` optimized backdrops with safe-URL checks)
- **Safety:** All detail, stream, redirect, subtitle-asset, deep-link, and update URLs are validated against private/loopback/reserved/credentialed host rules, backed by `SafePublicDns` across OkHttp clients to reject DNS-rebinding private/ULA/NAT64/Teredo/6to4 IP answers.

## Aplex Cloud (Firebase Auth + Cloudflare Worker + Neon Postgres)

- **Base URL:** `https://aplex-api.aplex-cinema.workers.dev` (live Worker verified `2026-12-27` with `11/11` `node --test` cases + live `/health` and `/api/config` `HTTP 200` checks)
- **Database & Auth:** Required **native Google Sign-In** at launch powered by **Firebase Authentication (`aplex-cinema-cloud`, Google-only provider)** + **Android Credential Manager** (displays Aplex logo directly in Android account sheet, zero Chrome redirect or password forms; Worker verifies RS256 Bearer tokens via Google JWKS and maps users atomically via `aplex_auth_links` + **Neon Postgres**, retaining legacy session-cookie fallback); local cloud session marker uses fail-closed Android Keystore AES-256-GCM encryption with volatile-memory fallback on Keystore error
- **Endpoints:**
  - `GET /health` — public service and database readiness check
  - `GET /api/config` — public config (`apiVersion`, `flags`, `config`, `changelog`; **`authBaseUrl` removed**)
  - `GET /api/me` — optional session lookup (Firebase `Bearer` JWT RS256 verification or legacy `SESSION_TOKEN_RE` cookie + short-TTL SHA-256 session cache purged on sign-out/account deletion)
  - `GET / POST /api/sync` — authenticated library/progress/settings sync (Android client batches `<= 250` rows / `<= 512 KB` per POST inside the `8 MB` cap; server clamps future timestamps `<= now + 300s` and bounds per-row payloads to `16 KB` / settings `2 KB`)
  - `GET / POST /api/notifications` — authenticated notification read state
  - `GET / POST /api/backup` and `GET / DELETE /api/backup/:id` — authenticated cloud backups (limit: 10 / 12 MB, enforced atomically via `pg_advisory_xact_lock` transaction)
  - `GET /api/devices` and `DELETE /api/devices/:id` — authenticated device management
  - `GET / POST /api/profiles` — authenticated profile records (limit: 10/user, enforced atomically via `pg_advisory_xact_lock` transaction)
  - `DELETE /api/account` — authenticated account and cloud data deletion
  - `POST /api/sign-out` — authenticated session revocation
- **Protections:** CSRF origin / `X-Aplex-Client: android` verification on mutations, strict CORS allow-list, rate limiting, timestamp clamping, `cache-control: no-store`, `x-content-type-options: nosniff`, `x-frame-options: DENY`, `referrer-policy: no-referrer`.

## Updates

- App update checks query GitHub Releases on `thalalbinod208-cell/Aplex-Cinema` and verify APK package name, version, and signing certificate before opening the system installer.
- Never place API keys, tokens, cookies, passwords, or private keys in this document.
