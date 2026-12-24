# Authentication & Security

## Sign-In Methods
- **Email & Password** — Bcrypt-hashed credentials. Users can change or set their own password in **Settings**.
- **Passkeys (WebAuthn)** — Passwordless login managed in **Settings**.
- **OIDC (e.g. Pocket ID)** & **Google OAuth** — Configure via environment variables or **Admin Panel → OIDC & Auth**.
  - Supports **group-based admin mapping**, **backchannel logout**, and **Linked Accounts** (`?link=1`).
  - Automatically syncs profile avatars (`picture` claim) from OIDC/Google into the account button.
  - **Android App Passkey Login** — The `rustrecipes-android` companion app opens `/login/oidc?mobile=1` and `/login/google?mobile=1` in a **Chrome Custom Tab** so passkeys (e.g. Pocket ID) work natively, then redirects back via `rustrecipes://auth/callback` to hand the `admin_session` cookie into the app's WebView.

## Two-Factor Authentication (TOTP MFA)
- Enable under **Settings → Two-Factor Authentication** with any authenticator app (QR code + 8 single-use SHA-256 recovery codes).
- Enforced on **both local logins and SSO logins** (OIDC & Google): after SSO callback, an encrypted 5-minute `mfa_pending` cookie is issued and users complete `/login?mfa=1` before `admin_session` is created.

## Admin Auth Controls
- **SSO-Only Mode** (`sso_only_mode`) — Disables local email/password and passkey login on both the API (`/api/v1/auth/login`) and login modal when an SSO provider is configured.
- **Public Registration** (`allow_registration`) — When disabled:
  - Hides the **Register** tab in the login modal.
  - Rejects `POST /register` with `403`.
  - Blocks brand-new OIDC/Google SSO signups from auto-provisioning accounts.
- **Allowed Signup Domains** — Restricts registration to specific email domains.

## Active Sessions
Under **Settings → Active Sessions**, view every signed-in device (provider, user agent, IP, last seen) and revoke individual sessions or sign out all other devices. Raw session tokens are never exposed over the API.

## API Tokens & OAuth Grants
Manage personal bearer tokens for scripts/integrations and revoke connected OAuth/MCP client grants under **Settings**.
