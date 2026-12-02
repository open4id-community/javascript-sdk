# Open4ID Web SDK — User Guide

The Open4ID web SDK (`@open4id/sdk`) provides a framework-independent
TypeScript/JavaScript authentication client and an optional login element.
Use it in a browser game or application with your own UI or the built-in
dialog. See the [SDK reference](README.md) for all methods and provider
details.

## Contents

1. [Requirements and installation](#requirements-and-installation)
2. [Publisher setup](#publisher-setup)
3. [Configure and bootstrap](#configure-and-bootstrap)
4. [Sign-in and accounts](#sign-in-and-accounts)
5. [Built-in login UI](#built-in-login-ui)
6. [Social providers](#social-providers)
7. [Sessions and storage](#sessions-and-storage)
8. [Tracking and server callbacks](#tracking-and-server-callbacks)
9. [Payments](#payments)
10. [Errors, security, and troubleshooting](#errors-security-and-troubleshooting)

## Requirements and installation

Use a modern browser with JavaScript, HTTPS, and support for the browser
features used by the SDK. Provider sign-in requires popups and network access.
Install the package with npm:

```sh
npm install @open4id/sdk
```

For an example host, see
[`web-sdk-minimal`](../../examples/web-sdk-minimal) or
[`web-sdk-minimal-ui`](../../examples/web-sdk-minimal-ui).

## Publisher setup

In the Publisher Portal, enable the web platform for the application and
environment, register the exact game origin and OAuth redirect URI, enable
the desired login methods, and issue a public SDK key. For example, register
`https://game.example.com` as an origin and
`https://game.example.com/open4id/callback` as a redirect URI. Scheme, host,
port, path, and trailing slash matter.

Local HTTP loopback origins are for development only. For the local Open4ID
tunnel, the API is `https://local.open4id.com/api`; register the actual game
origin and redirect separately. Never put `sdk_sk_...` or provider secrets
in browser code.

## Configure and bootstrap

```ts
import { createAuthClient } from '@open4id/sdk';

const auth = createAuthClient({
  appId: 'app_0123456789abcdef',
  environment: 'production', // development, sandbox, or production
  publicSdkKey: 'sdk_pk_REPLACE_WITH_PUBLIC_KEY',
  redirectUri: 'https://game.example.com/open4id/callback',
  // endpoint defaults to https://id.open4id.com/api
});

const bootstrap = await auth.bootstrap({ platform: 'web' });
```

Bootstrap discovers login methods and app metadata. `getBootstrap()` reads
the most recent snapshot without making a request. In a browser the SDK uses
the page origin; server-side hosts must supply an appropriate registered
origin. Register the exact callback and origin before testing.

## Sign-in and accounts

After bootstrap, select one sign-in method:

```ts
const guest = await auth.continueAsGuest();
console.log('Guest:', guest.userId);

// Alternative for an existing account:
const session = await auth.signInWithPassword(email, password);
const user = await auth.getUser();
```

Account operations include `register`, `resendVerification`, `verifyEmail`,
`requestPasswordReset`, `resetPassword`, `linkEmail`, and `deleteAccount`.
Link an email to a guest to make the identity usable across devices. Email
verification and reset require handling the emailed links; confirm before
permanent account deletion. See [headless flows](README.md#headless-flows).

## Built-in login UI

The optional `<open4id-auth>` custom element supports email, guest, provider
buttons and account flows. Bind it to the configured client and bootstrap:

```html
<dialog id="login-dialog"><open4id-auth></open4id-auth></dialog>
```

```ts
import { defineOpen4IDAuthElement } from '@open4id/sdk/ui';

defineOpen4IDAuthElement();
const login = document.querySelector('open4id-auth')!;
const dialog = document.querySelector<HTMLDialogElement>('#login-dialog')!;
login.setAuthClient(auth);
login.setBootstrap(bootstrap);
login.setLocale('en'); // en (default), fr, tr, ja, ko; others fall back to en
login.addEventListener('open4id-signed-in', () => dialog.close());
login.addEventListener('open4id-signed-out', () => {
  // Update your account UI.
});
dialog.showModal(); // Invoke from the host's login action.
```

The element uses bootstrap readiness to show available providers. The guest
capability and visibility of the guest button are separate settings.
Re-bootstrap and rebind the snapshot when configuration changes. See
[dialog element](README.md#dialog-element-open4idsdkui) for attributes,
events, and account modes.

## Social providers

Google, GitHub, Facebook and Apple use provider-specific popup flows. Enable
each provider in the Portal and configure its callback and credentials in the
provider console. Do not put provider secrets in your application.

For a custom UI, call the relevant method from a user gesture:

```ts
const session = await auth.signInWithGitHubPopup();
// Also available: signInWithGooglePopup(), signInWithFacebookPopup(),
// and signInWithApplePopup().
```

Browsers may block popups started outside a click handler. For Google and
Apple, preload the provider script as described in
[social popups](README.md#social-popups); the built-in UI handles its own
preloading. GitHub and Facebook callback pages and Apple return URLs must
match the configured provider setup. User cancellation and timeout are
distinct from a successful login.

## Sessions and storage

The default session is in memory and is lost on reload. Call
`auth.ensureSession()` before work that needs a valid token; `auth.refresh()`
rotates the session, and `auth.signOut()` revokes it where possible and
clears local state.

To opt into persistence within the current tab:

```ts
import { createAuthClient, SessionStorageSessionStore } from '@open4id/sdk';

const auth = createAuthClient({
  appId: 'app_0123456789abcdef',
  environment: 'production',
  publicSdkKey: 'sdk_pk_REPLACE_WITH_PUBLIC_KEY',
  redirectUri: 'https://game.example.com/open4id/callback',
  storage: new SessionStorageSessionStore('open4id.session.app_0123456789abcdef'),
});
```

`LocalStorageSessionStore` survives browser restarts but increases exposure
on shared machines and to XSS. Namespace stored sessions by app, use a
strong Content Security Policy, and never log tokens. See
[session persistence](README.md#persistence-opt-in-storage-adapters).

## Tracking and server callbacks

`auth.appOpen()` optionally records an app-open event.
`auth.trackEvent('level_completed')` records an explicit publisher event
that must first be declared in the Portal. Events are buffered and
best-effort; do not use their counts as a financial audit trail.
`auth.setTrackingEnabled(false)` disables publisher event tracking.

If configured in the Portal, a fresh login can send a best-effort receipt to
your server. Your server must verify the access token using its server-side
credentials; never expose those credentials in JavaScript. Callback failure
does not invalidate the player's session. See
[publisher server callback](README.md#publisher-server-callback-optional-login-receipt).

## Payments

The SDK exposes direct PayPal checkout through `auth.payments`. Configure
PayPal, the product and the HTTPS return URL in the Publisher Portal first:

```ts
const checkout = await auth.payments.createCheckout({
  productId: 'premium',
  returnUrl: 'https://game.example.com/payment/return',
});
window.location.assign(checkout.approvalUrl);
```

Without `email`, checkout requires a signed-in session and a product that
allows signed-in checkout. Eligible account-less products may instead pass
`email`; license activation is available through
`auth.payments.activateLicense({ email, code })`. A browser return from
PayPal is **not proof of payment**: show a pending state and read
server-derived entitlements with `auth.entitlements.current()`. Treat
payment confirmation and license delivery as server-controlled.

The browser SDK does not provide the native Play Billing or StoreKit
adapters. Those belong to the Android, iOS and Flutter SDKs. Never unlock
paid features solely from a browser claim.

## Errors, security, and troubleshooting

Catch SDK errors and branch on their stable key or code, not localized text.
Do not log access tokens, refresh tokens, credentials or provider codes.

| Symptom | Check |
| --- | --- |
| Bootstrap rejected | App ID, environment, public key, enabled web platform and exact origin. |
| Guest or password authorization rejected | Login policy and exact registered redirect URI and origin. |
| Popup blocked | Start it from a user gesture; allow popups and preload where needed. |
| Social callback fails | Provider enabled, callback URI registered exactly, and callback page reachable. |
| Session lost on reload | Memory-only is the default; explicitly select a suitable session store. |
| Server callback fails | Enable it in the Portal, verify its URL and CORS, and inspect callback errors. |

Use TLS, guard against XSS, and treat the public SDK key as an identifier,
not a secret. Validate sensitive decisions on your server.
