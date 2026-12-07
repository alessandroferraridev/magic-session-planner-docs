# Authentication

Status: accepted on 26 November 2026; provider availability updated on 2 December 2026. Google and Apple are the only supported sign-in methods on both iOS and Android. Decision of 2 December 2026: Google and Apple are both implemented-ready, but **Apple is disabled** until the paid Apple Developer Program is funded, and the first distribution is a directly installed (sideloaded) Android APK without store publication. NestJS owns users, linked identities, authorization, and application sessions. There are no local usernames/passwords, magic links, recovery codes, email collection requirement, or email delivery service. Any future email authentication needs a separate scope change.

## Provider availability

Provider support is code; provider availability is configuration. Every flow, rule and test in this document applies to both providers, but a deployment only accepts the providers it enables:

| Layer | Setting | Current value |
| --- | --- | --- |
| API | `AUTH_PROVIDERS` (comma-separated, validated at startup, never empty) | `google` in staging and production |
| API contract | `GET /v1/auth/providers` (public, non-personal, cacheable five minutes) lists enabled providers and their per-platform flow | Google only |
| API enforcement | Every provider-specific auth route refuses a disabled or unknown provider with `403 AUTH_PROVIDER_DISABLED` before any work | Apple refused |
| App build | `APP_APPLE_SIGN_IN` adds the iOS Sign in with Apple capability and lets the build offer Apple | `false` |
| App UI | Shows providers enabled by the API **and** supported by the build, in the API's order | Google |

Consequences while Apple is disabled: every account has a single Google identity, so linking a second provider is not offered and losing Google access cannot be recovered in the app (the recovery rule below still applies). No Apple registration, service identifier, key, callback or server notification endpoint is provisioned or reachable.

Enabling Apple later requires, in order: the Apple Developer Program membership; the App ID with the Sign in with Apple capability and the service identifiers listed below; Team/Key IDs and the private key as deployment secrets; the Android browser callback on the stable API hostname; the Apple-specific tests and real-provider smoke checks; then `AUTH_PROVIDERS=google,apple` on the API and `APP_APPLE_SIGN_IN=true` builds. iOS store publication also depends on it: App Store Review Guideline 4.8 asks apps that use a third-party login such as Google to offer an equivalent privacy-preserving option, which Sign in with Apple provides.

### Enabling Apple: deployment configuration

The API refuses to start with `AUTH_PROVIDERS` including `apple` unless every value below is set (names only; values are provisioning outputs kept as deployment secrets):

| Variable | Purpose |
| --- | --- |
| `APPLE_BUNDLE_ID` | App ID: audience of native iOS ID tokens and client of their authorization codes |
| `APPLE_SERVICE_ID` | Services ID of the environment: audience of the Android browser flow |
| `APPLE_TEAM_ID`, `APPLE_KEY_ID`, `APPLE_PRIVATE_KEY` | Sign in with Apple key (PKCS#8) used to sign the short-lived client secret |
| `APPLE_REDIRECT_URI` | Registered callback `https://<api host>/v1/auth/apple/callback` |
| `APPLE_APP_RETURN_URL` | Fixed app return route `<app scheme>://auth/apple` (staging scheme `magicsessionplanner-staging`); must equal the app's `extra.appleReturnUrl` |
| `AUTH_CREDENTIAL_KEY` | Base64 of 32 random bytes; encrypts Apple revocation credentials outside PostgreSQL |

The scheduled maintenance run also needs the Apple variables and `AUTH_CREDENTIAL_KEY` in its GitHub environment to retry queued grant revocations.

## Identity and onboarding

- Identify users by an internal UUID and a unique verified provider issuer/subject pair. Allow one Google and one Apple identity per user. Never merge by matching email or public name; reject linking an identity already attached to another user with `409 IDENTITY_ALREADY_LINKED`. Account merging and ownership transfers are outside the MVP.
- Let users choose an editable Unicode display name, 2 to 40 characters after trimming, without uniqueness requirements. Reject control characters. It is public profile data, never a login identifier. Do not persist provider email or avatar metadata in the MVP.
- First sign-in creates an account transactionally under the identity uniqueness constraint. Require a display name, an explicit 18+ declaration, and acknowledgement of versioned privacy information and acceptance of terms/community rules before enabling discovery or hosting. Store declaration/acknowledgement timestamps and policy version, not date of birth or identity documents. An incomplete account can only finish onboarding, manage its sign-in methods, or delete itself.
- Explicitly link a second provider from account settings. Require fresh verification of an already linked provider and of the new identity, both within five minutes and bound to the same single-use linking transaction. Lock the user row and enforce identity uniqueness transactionally.
- Unlink only after fresh verification with the provider that will remain. Never unlink the last identity. Unlinking also revokes the provider grant where supported and removes its stored credential through a retryable protected operation. Unlinking revokes all application sessions, including the current one; sign in again with the remaining provider. Explain this before confirmation. Linking alone does not revoke other devices.

## Platform and library choices

| Concern | Accepted implementation |
| --- | --- |
| Google on Android | Local Expo module (`modules/google-credential-sign-in` in the app repository) over Android Credential Manager (`androidx.credentials` 1.6.0 + `googleid` 1.1.1, the newest release compatible with the Kotlin 2.2 toolchain of Expo SDK 58), "Sign in with Google" with the server client ID and the transaction nonce; returns only the ID token. Chosen on 2 December 2026 instead of `@react-native-google-signin/google-signin`: its free version relies on Google's deprecated legacy Android Sign-In SDK without nonce support, and its Credential Manager version is paid |
| Google on iOS | Added with iOS distribution (Google Sign-In iOS SDK with nonce, server client ID and an iOS OAuth client); the app reports the platform as unsupported until then |
| Google on web | Google Identity Services in the browser with the Web client ID and the transaction nonce; the ID token goes through the same exchange with `platform: "web"`. The web origin is listed in the Web client's authorized JavaScript origins ([Web target](./web.md)) |
| Apple on web | Unavailable until Apple is enabled; then Sign in with Apple JS with the environment's Services ID |
| Apple on iOS | `expo-apple-authentication`, with a server-issued nonce and server-side token/code verification |
| Apple on Android | Apple authorization-code browser flow opened with `expo-web-browser`; HTTPS `POST /v1/auth/apple/callback` on the stable API hostname, followed by a verified app return |
| Server verification | `jose` for every provider and for application JWTs: provider JWKS (Google, Apple), RS256 only, issuer allowlist with normalized spelling, audience, expiry, and the nonce compared by hash in constant time. Exchange codes at provider HTTPS endpoints when a flow needs them; verify state and PKCE where supported. `jose` replaces `google-auth-library` so one ESM-native verifier serves both providers and tests can inject controlled key sets through dependency injection without any configuration bypass |
| Device secrets | `expo-secure-store` for refresh credentials; access token in memory. No tokens in ordinary query persistence, AsyncStorage, URLs, or logs. On web the refresh token is kept in `localStorage` under the conditions in [Web target](./web.md#platform-differences) |
| Application identifiers | Production bundle/package `com.alessandroferraridev.magicsessionplanner`; staging adds `.staging`. Production scheme `magicsessionplanner`, staging `magicsessionplanner-staging` |
| Apple service identifiers | Production `com.alessandroferraridev.magicsessionplanner.web`; staging adds `.staging`. Group each service with its environment's primary Apple App ID |

Google requires native configuration/development builds; Apple's Expo SDK is iOS-only. Android browser auth is an explicit requirement. See [Expo Google sign-in](https://docs.expo.dev/guides/google-authentication/), [Expo AppleAuthentication](https://docs.expo.dev/versions/latest/sdk/apple-authentication/), [Apple web configuration](https://developer.apple.com/help/account/capabilities/configure-sign-in-with-apple-for-the-web), and [Apple authorization and app return](https://developer.apple.com/documentation/signinwithapplerestapi/request-an-authorization-to-the-sign-in-with-apple-server).

Register exact HTTPS callbacks on the assigned staging/production `vercel.app` hostnames; no purchased domain is assumed. Client IDs, Apple Team/Key IDs, signing fingerprints, credentials, and assigned hostnames are provisioning outputs, not product decisions. Registrations do not already exist. Google needs a Web client (server verification) and an Android client bound to the package name and the release signing certificate SHA-1 published in the app README. Verify each enabled provider on each distributed platform before completing auth; Apple verification happens when it is enabled.

Provisioned Google OAuth clients (2 December 2026, Google Cloud project in Testing publishing status, test users added explicitly; client IDs are public identifiers, not secrets):

| Client | Type | Value / binding | Used by |
| --- | --- | --- | --- |
| Server | Web application (no redirect URIs; authorized JavaScript origins: the web app hostnames) | `634233870593-r93muhptrnrjuolfp2f2emt9g20fstpq.apps.googleusercontent.com` | API audience check (`GOOGLE_WEB_CLIENT_ID`, set on `msp-api-staging`) and the app's `webClientId` |
| Android staging | Android | package `com.alessandroferraridev.magicsessionplanner.staging`, release certificate SHA-1 `6E:BF:A1:AF:A5:16:AB:FC:9B:7C:E4:BE:9B:D2:9A:4C:A4:77:03:18` | Google Play services authorizes the signed APK; not referenced in code |

A production Android client (base package) and an iOS client are added when those builds are distributed. Testing status limits sign-in to listed test users (at most 100), which suits the invited pilot; production publishing status needs Google's review first.

## Implementation status

Implemented on 2 December 2026 (API #12–#14, app #8–#9): Google sign-in on Android with single-use transactions (installation-bound, S256 verifier, nonce), first sign-in account creation with concurrent-safe identity uniqueness, returning sign-in, RS256 access tokens with key rotation support, rotating refresh tokens with reuse revocation, 30/90-day limits, per-request session/account checks, logout, logout-all, device list and per-device revocation, profile and versioned 18+/policy onboarding, the display-name filter and PostgreSQL throttles; explicit linking/unlinking (link/unlink transactions, fresh proofs issued within five minutes and bound to the transaction nonce, never merging accounts, last-identity protection, unlink revokes every session, five attempts per hour per user); the Apple flows behind the disabled provider flag (native iOS exchange with the authorization code, Android browser callback with a 60-second completion code redeemed by `POST /auth/complete`, verified server notifications, AES-256-GCM encrypted revocation credential and retryable grant revocation); daily bounded retention of auth transactions, sessions, consumed refresh tokens and throttle buckets. All Apple paths are covered by controlled-issuer and controlled-Apple-client tests; Apple's real endpoints are never called until Apple is enabled. Not yet: Google on iOS (with iOS distribution), real-provider Apple smoke checks (need the Apple Developer Program) and account deletion with Apple grant revocation (later step).

## Transactions, callbacks, and abuse prevention

Create a random single-use authentication transaction with a ten-minute lifetime, nonce, environment/provider allowlist, and app-generated challenge. Native exchanges/browser returns prove transaction ownership; an intercepted URL scheme alone cannot authenticate. Browser return carries only a one-time opaque completion code, valid 60 seconds and redeemable with the app-held verifier. Provider tokens and application refresh tokens never appear in URLs. Use the system browser and fixed allowlisted return routes.

Cache provider public verification keys according to provider cache/rotation guidance; never accept an unknown key without verified refresh. Use PostgreSQL-backed atomic throttles shared across serverless instances: start/exchange at most 10 attempts per ten minutes per installation and privacy-preserving IP bucket, refresh at most 60 per minute per auth session, and linking/unlinking/deletion at most five attempts per hour per user. Expire throttle buckets within 24 hours; never log credentials or raw IP/location histories. Return `429` with a bounded retry delay. Recheck current account/session state inside sensitive mutation transactions.

Follow [OWASP OAuth guidance](https://cheatsheetseries.owasp.org/cheatsheets/OAuth2_Cheat_Sheet.html). Pin supported compatible package versions/lockfiles during scaffolding; reviewed dependency upgrades are maintenance rather than unresolved product choices.

## Application sessions and revocation

| Policy | Accepted behavior |
| --- | --- |
| Devices | Multiple concurrent devices; settings list sessions and allow current-device/all-device logout |
| Access token | RS256 JWT, 15-minute lifetime, fixed issuer/audience, `sub`, auth session ID, issued/expiry times and `kid`; reject unexpected algorithms |
| Refresh token | Random 256-bit opaque secret, SHA-256 hash at rest, atomic single-use rotation; 30-day inactivity expiry and absolute 90-day session lifetime |
| Reuse detection | Reusing a consumed refresh token revokes its entire auth session/family. Serialize refreshes in-app; after an ambiguous refresh failure, sign in again rather than retry a consumed secret |
| Immediate enforcement | Every protected API request validates JWT plus current non-revoked session/account in PostgreSQL. Logout/deletion stop existing access tokens immediately; this is request authorization, not notification polling |
| Sensitive actions | Provider verification within five minutes for linking, unlinking, and account deletion; logout needs no new provider consent |
| Provider revocation | Verified Apple server notifications, provider invalid-grant responses, and revoked/disabled identities revoke all application sessions when observed. External Google changes are not guaranteed instantly detectable without a provider signal; the absolute session limit still applies |
| Account deletion | Fresh proof, then atomically revoke sessions, cancel active hosting and withdraw active participation before acknowledgement; grant revocation and physical purge follow asynchronously |
| Signing keys | Rotate every 90 days and on suspected compromise. Keep normal previous verification keys 24 hours; emergency removal immediately invalidates affected tokens. Keys stay deployment secrets |

Retain an encrypted provider refresh/revocation credential only where required for provider token revocation, notably Apple account deletion. Keep the encryption key outside PostgreSQL; request no unrelated provider API scopes. Provider credentials are separate from application refresh tokens. Test Apple's revoke flow before launch, including deletion when the app session originated from Google.

## Deletion and demonstration boundaries

Follow the [immediate security transaction](./data-and-api.md#immediate-security-transactions) for deletion and account suspension. A deleting profile remains disabled until purge and cannot be restored through social login; after purge a later sign-in creates a new UUID with no old access. No demo role or fixture is an authentication credential: the public signed-out demo uses a separate local adapter and never issues an API access token. Provider verification remains mandatory for every real account.

## Recovery and completion criteria

Users recover Google/Apple access through that provider. Either already linked identity resolves the same account. If access to every linked provider is lost, there is no independent app recovery or support-based identity reassignment. Explain this and offer linking the second provider in settings.

Auth completion (for the enabled providers; Apple-specific items when Apple is enabled) requires working registrations, first/returning sign-in, 18+ onboarding, linking/unlinking, immediate access revocation, rotation/reuse detection, provider grant revocation, and deletion. Unit, integration, HTTP E2E and native E2E cover forged/replayed credentials, expired proofs, cross-account linking, last-provider protection, concurrent refresh, wrong-environment callbacks, and identical display names. Recorded real-provider checks on the distributed platforms (currently Google on Android) complement controlled issuer tests; Apple is covered by controlled issuer tests until enabled. These are implementation tasks; no authentication product decision remains open.
The API integration follows [NestJS authentication](https://docs.nestjs.com/security/authentication). Retention and credential cleanup are specified in [Operations](./operations.md#retention-schedule); test suites and release scenarios are specified in [Testing strategy](./testing-strategy.md).
