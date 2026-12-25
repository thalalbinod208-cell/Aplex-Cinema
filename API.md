# Aplex Cinema — External Services & API Overview

> This is a **release-only repository** — no Android or backend source code is included here. This document summarizes public service endpoints used by `Aplex.apk` **v1.0.1** (build `44`).

## Catalog & Media

- **Default catalog origin:** `https://hdplay4u.net` (HTTPS enforced; mirror fallback supported)
- **Search & accelerated categories:** `/api/search.php` (14/16 provider/filter feeds use fast JSON responses; `Latest` and `All` use page parsing)
- **Images:** TMDB poster and backdrop CDN (`w780` optimized backdrops with safe-URL checks)
- **Safety:** All detail, stream, redirect, deep-link, and update URLs are validated against private/loopback/credentialed host rules.

## Optional Aplex Cloud (Live Worker v15)

- **Base URL:** `https://aplex-api.aplex-cinema.workers.dev`
- **Database & Auth:** Neon Postgres + Neon Auth (opt-in; passwords never stored on device; local session cookie encrypted with Android Keystore AES-256-GCM)
- **Endpoints:**
  - `GET /health` — public service and database readiness check
  - `GET /api/config` — public config (`apiVersion`, `flags`, `config`, `changelog`; **`authBaseUrl` removed**)
  - `GET /api/me` — optional session lookup
  - `GET / POST /api/sync` — authenticated library/progress/settings sync
  - `GET / POST /api/notifications` — authenticated notification read state
  - `GET / POST /api/backup` and `GET / DELETE /api/backup/:id` — authenticated cloud backups (limit: 10 / 12 MB)
  - `GET /api/devices` and `DELETE /api/devices/:id` — authenticated device management
  - `GET / POST /api/profiles` — authenticated profile records (limit: 10/user)
  - `DELETE /api/account` — authenticated account and cloud data deletion
  - `POST /api/sign-out` — authenticated session revocation
- **Protections:** CSRF origin / `X-Aplex-Client: android` verification on mutations, strict CORS allow-list, rate limiting, `cache-control: no-store`, `x-content-type-options: nosniff`, `x-frame-options: DENY`, `referrer-policy: no-referrer`.

## Updates

- App update checks query GitHub Releases on `thalalbinod208-cell/Aplex-Cinema` and verify APK package name, version, and signing certificate before opening the system installer.
- Never place API keys, tokens, cookies, passwords, or private keys in this document.
