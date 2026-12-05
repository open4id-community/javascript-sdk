# Changelog

## 1.1.1 (2026-12-05)

- **Installation registration on bootstrap**: `bootstrap()` now sends the
  locally minted `device_id` in the request body (browser calls only; an SSR
  caller has no persistent installation and sends none), so the publisher
  dashboard counts a new installation even when the host never calls
  `appOpen()`. The Core API registers the id in `app_devices` without touching
  open counters or player attribution; older servers reject the unknown field,
  so this release requires a Core API that accepts it.
- `appOpen()` and `bootstrap()` keep sending `X-Open4ID-SDK-Version` (now
  `1.1.1`) and `X-Open4ID-Api-Version`, which the Core API stores as
  `last_sdk_version` telemetry.

## 1.1.0 (2026-12-02)

- **Direct PayPal player payments**: `payments.createCheckout({ productId,
  returnUrl, platform?, email? })` starts a durable server-side checkout for
  `web`, `macos`, `windows`, or `linux`; store-distributed mobile clients are
  rejected. `payments.activateLicense({ email, code })` activates an
  email-and-code license, `payments.resendLicense(...)` rotates a license
  code, and `entitlements.current()` reads the server-derived entitlements
  for the signed-in player. A browser return from PayPal is a pending state
  only: payment is proven by the server-to-server webhook, so hosts refresh
  entitlements instead of trusting return parameters.
- **UI locales**: the built-in element and dialog ship `fr`, `tr`, `ja`, and
  `ko` message tables next to `en` (default) and the undocumented `vi`.
  `setLocale('fr' | 'tr' | 'ja' | 'ko')`; unknown tags fall back to English.
  Key parity is enforced by the test suite.
- SDK request headers identify this release as `1.1.0`.

## 1.0.2 (2026-11-21)

- **Guest identity continuity**: guest authorization requests now carry the
  persisted SDK installation identifier so repeated guest sign-in on the same
  installation preserves the guest identity.
- Player API request bodies consistently include the existing `device_id`
  attribution field.
- **Publisher events**: `trackEvent(name, { value?, occurredAt?, origin? })` on
  `Open4IDClient` and `Open4IDAuthClient` sends `POST /client/events`, the
  explicit counterpart of the automatic `appOpen()` ping. Events are batched
  (20 events or 10 s), retried on network/`429`/`5xx` up to five times,
  persisted in `localStorage` (100 events / 7 days) so a reload or a closed
  tab does not lose the tail, flushed with `sendBeacon` on `pagehide`, and
  attributed to the signed-in player when a session exists. `trackEvent()`
  never throws; invalid names/values/timestamps are dropped with one console
  warning. `setTrackingEnabled(false)` clears the buffered and persisted
  queue and stops sends — `appOpen()` is unaffected. Numbers are
  at-least-once: a retry can inflate counts.
- **Fixed: the installation id was re-minted on every read.** The UUID
  validator required five hex characters in a v4 UUID's fourth group, so
  every valid id failed the check and `getDeviceId()` minted a new one on
  each call (only hidden in storage-less runtimes, where the ephemeral
  fallback happened to be stable). Device-salted app-open and event rows
  therefore looked like a new installation per call. The id is now stable
  across reads and instances on one origin.
- SDK request headers identify this release as `1.0.2`.

## 1.0.0 (2026-11-15)

First stable release: the headless client and `<open4id-auth>` element APIs
are now covered by semver. No breaking changes against `0.4.2` — the two
additions below are the release.

- **App-open analytics**: `appOpen()` sends the fire-and-forget cold-start
  ping to `client/app_open` with a locally minted installation id
  (`getDeviceId()`, random UUID v4 persisted in `localStorage`, ephemeral in
  memory when storage is unavailable). The ping never throws and never
  blocks startup; the server stores only a salted hash of the id.
  `resetDeviceId()` is the debug/support reset hook. The ping is skipped
  when no origin is available (SSR without an explicit origin), matching
  the web key's origin binding.
- **Signed-out account deletion**: `requestAccountDeletion(email)` posts
  `client/player_deletion_request` and emails the same single-use 30-minute
  token family as the password reset. The link targets the game origin's
  `/delete-account` page, or the Portal `/player-delete-account` page when the
  request carries no game origin. Malformed addresses throw
  `SdkValidationError` locally; unknown addresses still answer the generic
  `202`. Signed-in players keep using `deleteAccount()`.

## 0.4.2 (2026-11-13)

- **Guest button visibility**: the bootstrap `login` block gains
  `guestButtonVisible` (wire `guest_button_visible`), split from
  `guestEnabled`. The capability keeps gating guest identities and
  guest-bound payments; the flag only decides whether `<open4id-auth>`
  renders "Continue as guest". It defaults to `guest_enabled` when the wire
  omits it, so older Core API responses behave exactly as before. Anonymous
  checkout is `guest_enabled: true` with `guest_button_visible: false`.

## 0.4.1

- **GitHub provider mark**: the element's inline glyph is now the web app's
  canonical octocat (`apps/app.open4id.com/public/icons/github.svg`, viewBox
  98x96 — the artwork the Android/iOS SDKs and the Flutter package vendor).
  The previous 16-unit glyph closed its outline with a straight chord, so
  the mark rendered with a flat right edge.
- **Provider buttons**: the Apple mark is scaled 1.2× (its narrower glyph
  read small in the shared 1.1rem box, matching the native SDKs) and long
  labels no longer wrap — the row reserves clearance past the
  absolutely-positioned mark, with `white-space: nowrap` and ellipsis for
  extreme cases, so "Sign in with Facebook" stays on one line in narrow
  hosts.

## 0.4.0

- **Shared Portal callback defaults (GitHub/Facebook only)**: the popup
  callback defaults now live on the Portal instead of the game origin —
  GitHub `https://app.open4id.com/github-callback`, Facebook
  `https://app.open4id.com/facebook-callback` (mirroring the native SDKs'
  per-app Portal bridges; `DEFAULT_PORTAL_ORIGIN` is exported). Both are
  plain GET redirects the Portal bridge completes, so they work from any
  page origin; the SDK packs the opener
  origin into the provider state, and the shared Portal callback pages
  target it when posting `{code, state}` back — cross-origin popups
  complete without the game hosting a callback page. Game-hosted callback
  pages keep working (unpacked states fall back to the page origin), and
  explicit `callbackUri` / element-attribute overrides still win (use them
  for localhost in development — GitHub/Facebook accept loopback HTTP).
  `deriveGitHubCallbackUri` / `deriveFacebookCallbackUri` no longer read
  the `redirectUri` input (accepted for compatibility); the Publisher
  preview shows the shared URL plus one bridge URL per enabled native
  platform.
- **Apple popup Return URL stays origin-derived, now HTTPS-only**: Apple's
  popup answers with `response_mode=web_message`, posting the response to
  the redirect_uri origin — a hard same-origin rule that a shared Portal
  Return URL cannot satisfy — so `resolveAppleReturnUri` keeps deriving
  the Return URL from the page's own origin (the registered redirect URI
  origin), and the Publisher preview shows one Return URL per registered
  redirect URI (their origins) plus the native bridges. Apple also never
  accepts HTTP (no localhost exception), so an HTTP origin is rejected
  locally with the dedicated `client.auth.https_required` code — mapped
  by the `<open4id-auth>` element to an actionable hint — instead of
  Apple's cryptic `invalid_request` inside the popup; local testing
  needs an HTTPS page origin (`https://localhost` with a local
  certificate, a tunnel, or a deployed environment).
- **Facebook Sign-In (popup)**: new `signInWithFacebookPopup()` on the
  headless client and the `<open4id-auth>` Facebook button. The SDK opens
  a popup at the Facebook OAuth dialog (pinned Graph API `v26.0`,
  `scope=email`) bound to the game callback URI (default the shared Portal
  bridge `https://app.open4id.com/facebook-callback`, overridable via
  `FacebookPopupSignInOptions.callbackUri` or the element's
  `facebook-callback-uri` attribute / `setFacebookCallbackUri()`), then
  posts `facebook_code` + `facebook_redirect_uri` to
  `POST /api/client/player_facebook_authorize` exactly like the GitHub
  flow; the server exchanges the code with the Vault-backed App Secret
  and answers the same single-use PKCE-bound authorization code. Requires
  the Facebook provider enabled in bootstrap (`login.facebook`); denial
  cancels with the popup error family. New exports:
  `handleFacebookPopupCallback()` (callback page postMessage forward),
  `FACEBOOK_CALLBACK_TYPE`, `deriveFacebookCallbackUri()` (Publisher
  preview derivation), and `FacebookPopupSignInOptions`. The GitHub
  waiter and callback-page handler were refactored into shared
  provider-agnostic internals — GitHub's exported shapes are unchanged.
- Examples gained `/facebook-callback` pages (minimal, UI-element,
  vanilla, Angular) and GitHub-parallel buttons; CDN pins synced to
  `0.4.0`.

## 0.3.1

- Forgot-password email format check: `requestPasswordReset()` rejects
  malformed addresses locally with `SdkValidationError`
  (`field_errors.email = invalid`, same shape rule as Core API) without
  any network call; unknown addresses still get the generic success so
  responses never reveal registration state. New `invalid_email` dialog
  text (en/vi) rendered by `<open4id-auth>` for both local and server
  (`400 client.player.invalid_request`) rejections.
- `SDK_VERSION` header (`X-Open4ID-SDK-Version`) synced to the package
  version (was stuck at `0.2.0`); README CDN pin updated to `0.3.1`.

## 0.3.0

- Safari popup fix (additive): new `preloadGooglePopup()` /
  `preloadApplePopup()` exports. The `<open4id-auth>` element warms both
  provider scripts when its buttons appear, and `signInWithGooglePopup()`
  / `signInWithApplePopup()` now open the provider popup synchronously
  inside the click call stack when preloaded (Safari blocks popups
  opened after an `await`); non-preloaded hosts keep the lazy fallback.
  A popup the browser still refuses throws `client.auth.popup_blocked`,
  which the dialog renders as an allow-popups hint instead of a generic
  failure. Custom-UI hosts should call the preload when their own
  provider buttons render.
- Docs: GitHub popup flow (`callbackUri` / `github-callback-uri`
  override), native per-app Portal bridge URLs
  (`.../github-callback/<package>` /
  `.../apple-callback/<package>`) for mobile hosts.

## 0.2.0

- Publisher server callback (opt-in, additive): after every fresh sign-in
  the SDK POSTs a login receipt
  (`{token_type, access_token, expires_in, scope, user}` — never a refresh
  token, verifier, or code) to the `server_callback` URL from bootstrap,
  gated strictly on its `enabled` checkbox. New `notifyServer()` manual
  replay, new `onServerCallbackError` listener, new
  `server_callback_disabled` / `server_callback_failed` error keys.
  Refresh rotation never re-notifies; delivery failure never invalidates
  the session. Verify server-side with
  `POST /api/server/player_verify_token` before trusting a receipt.
- New default endpoint: omitting `endpoint` now targets production
  (`https://id.open4id.com/api`, exported as `DEFAULT_ENDPOINT`) instead
  of failing validation. Explicit endpoints are unchanged.
- Docs: publisher receipt flow, production default, no self-host guidance.

## 0.1.3

- New `getConfig()` on `Open4IDAuthClient`: redacted-config passthrough
  (additive, backward compatible), so game code no longer needs the
  low-level client to display configuration.
- `Open4IDClient` and the `Open4ID` singleton are now marked
  internal/low-level (bootstrap only); new integrations should use
  `createAuthClient()`.
- Docs: README restructured around the two surfaces (quick start, dialog
  vs headless concepts, headless flows, sessions, errors); storage
  defaults made explicit (`MemorySessionStore` default, opt-in session/
  local stores) with the `storage` config shown in the quick start.

## 0.1.2

- `signInWithPopup` opens the blank popup synchronously in the click
  call stack before building the authorization URL (same pattern as the
  GitHub flow), so strict popup blockers no longer refuse it; an
  unnavigable popup fails fast with `popup_blocked`.
- New Publisher-tooling exports: `deriveGitHubCallbackUri`,
  `deriveAppleReturnUri`, `deriveWebOrigin` (plus `CallbackUriDerivation`
  type) — the exact rules the popup flows enforce.
- Malformed redirect URIs in the derivation helpers now throw typed
  `invalid_request` instead of a raw `TypeError`.
- Docs: popup-blocked fallback recipe (explicit, host-owned), GitHub
  repo quick start, `prepare` self-build for git installs and fresh
  clones.

## 0.1.0 — First release

Framework-agnostic Web JavaScript SDK for Open4ID player authentication.

### Headless client (`@open4id/sdk`)
- OAuth Authorization Code + PKCE S256: redirect (`signInWithRedirect` /
  `handleCallback`), popup (`signInWithPopup` / `handlePopupCallback`),
  dialog (`signInWithPassword`), guest (`continueAsGuest` / `linkEmail`).
- Provider popups: Google GIS, GitHub (game callback page), Apple
  (AppleID JS), all bound to the same PKCE code exchange.
- Registration, email verification, password reset, token refresh with
  rotation, revoke-on-sign-out, account deletion.
- `ensureSession(minValidityMs)` (Keycloak-style `updateToken`):
  no-op when still valid, one rotation otherwise; concurrent refreshes
  are single-flight and concurrent logins/refreshes serialize in start
  order. A sign-out/deletion/reset landing mid-flight wins.
- Only idempotent reads retry after a network flap or timeout;
  single-use exchanges never retry.
- Opt-in session persistence (`SessionStore`; memory default,
  `LocalStorageSessionStore`, `SessionStorageSessionStore`) with
  restore-on-configure and foreign/malformed blob rejection.
- Typed errors keyed by stable `client.auth.*` / `system.*` keys; error
  text is never translated, only UI strings are.

### Auth element (`@open4id/sdk/ui`)
- Shadow-DOM `<open4id-auth>` with sign-in, sign-up, forgot-password,
  link-email, and delete-account modes (English + Vietnamese).
- Session-aware: a held session renders the signed-in view (with a
  refresh prompt past the expiry skew) instead of the login form.
- Events: `open4id-signed-in` (detail always carries `provider`),
  `open4id-signed-out`, `open4id-account-deleted`.

### Packaging
- Prebuilt ESM `dist/` with declarations and sourcemaps (`npm run
  build`; also runs on `prepare` and `prepack`, so git installs and fresh
  clones self-build). `publishConfig.access` is public.
- Requires Node >= 18 (or a modern browser); WebCrypto Subtle needs a
  secure context for PKCE flows.
