# Web target

Decided on 7 December 2026: the app also runs in the browser, built from the same Expo project and deployed on Vercel. The web version offers the same product as the Android app (sign-in, onboarding, discovery, hosting, participation and the [scoreboard](./scoreboard.md)), with the differences listed here. This document owns the web-specific rules; product rules stay in their own documents.

## Build and hosting

| Item | Choice |
| --- | --- |
| Build | `expo export --platform web` with Expo Router single-page output (`web.output: "single"`), React Native Web and React DOM from the Expo SDK |
| Hosting | Vercel Hobby static deployment from the app repository: project `msp-web-staging` (production branch `dev`, region `fra1`, previews disabled) on its assigned `*.vercel.app` hostname. A production project `msp-web-production` from `main` is created with the pilot, like the production API, and stays disabled until then |
| Routing | All paths rewrite to `index.html` (`vercel.json`), so deep links such as `/sessions/<id>` open directly |
| Configuration | `EXPO_PUBLIC_API_BASE_URL` (the staging API) set as a Vercel build variable; the Google Web client ID comes from the app configuration as on Android. No secret is ever embedded in the bundle |
| Headers | `Content-Security-Policy` meta tag added at export: scripts only from the app's origin, `connect-src` limited to the app and the API origin, no third-party scripts. `vercel.json` adds `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy: geolocation=(self)` |
| Cost | Included Hobby static hosting and bandwidth only; no paid add-ons, analytics or custom domain |

## API changes

- CORS: the API allows the web origins listed in `WEB_ALLOWED_ORIGINS` (exact `https://` origins, no wildcards), methods used by the app, the `Authorization`, `Content-Type` and `Idempotency-Key` headers, and no credentials (the app sends a bearer token, never cookies). Requests from other origins receive no CORS headers. Local development adds `http://localhost:8081`.
- Authentication accepts `platform: "web"` in `POST /auth/:provider/start` and exchange. `GET /auth/providers` returns the web flow per provider in `flows.web` (Google: `web`; Apple: `unavailable`); starting a transaction for a provider unavailable on that platform answers `403 AUTH_PROVIDER_DISABLED`.

## Platform differences

| Area | Android/iOS | Web |
| --- | --- | --- |
| Google sign-in | Native Credential Manager module | Full-page redirect to Google's OpenID endpoint (`response_type=id_token`) with the API transaction nonce and a random state; Google returns to `/auth/google`, which checks the state (single use, 10 minutes, kept in `sessionStorage`) and sends the ID token through the same exchange (audience: the Web client ID). No Google script is loaded. The Web client lists the web origin as an authorized JavaScript origin and `<origin>/auth/google` as an authorized redirect URI |
| Token storage | `expo-secure-store` | Access token in memory only; refresh token in `localStorage`, rotated on each use with the existing reuse detection. Logout and revocation clear it. This is weaker than the device keystore, mitigated by the strict CSP, no third-party scripts besides Google and the 30/90-day limits |
| Installation ID | Secure store | Random ID in `localStorage`, listed as "Web browser" in the devices list |
| Current location | Expo Location (approximate) | Browser Geolocation through Expo Location, requested only on the explicit search action; HTTPS only. Denial shows how to allow location in the browser site settings and a retry |
| Date and time | Native pickers | Native browser date and time inputs |
| Push notifications | Expo push | Not available on web: the in-app inbox loads on entry, on returning to the tab and on explicit refresh, as when push is denied |
| Precise map (when built) | MapLibre React Native | MapLibre GL JS with the same Geoapify style and attribution |
| Layout | Phone layout | Same screens, centred with a maximum content width of 600 px; the scoreboard grid uses the full width |

## Tests and CI

- App CI adds a `Web export` job (the static export must build) to the required checks on `dev` once operational.
- Web E2E uses Playwright against the static export and the API E2E server (the same controlled Google test token as the device E2E build): sign-in, discovery with a mocked browser position, hosting and a scoreboard game. It runs on Linux runners with Chromium only.
- Unit/integration suites cover the web branches of storage, sign-in and date inputs.

## Setup actions for the maintainer

1. Link the Vercel CLI to the account (`vercel login`) and create `msp-web-staging` linked to the app repository.
2. In Google Cloud Console, Web client: add the web origin to *Authorized JavaScript origins* and `<origin>/auth/google` to *Authorized redirect URIs* (also `http://localhost:8081` and `http://localhost:8081/auth/google` for local runs).
3. Set `WEB_ALLOWED_ORIGINS` on `msp-api-staging` and redeploy.
