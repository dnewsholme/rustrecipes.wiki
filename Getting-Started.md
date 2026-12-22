# Getting Started

## Deployment
RustRecipes runs as a single container serving both the Axum API and the built React SPA.

### Environment Variables
| Variable | Purpose | Default |
| --- | --- | --- |
| `APP_BASE` | Subpath prefix (e.g. `/recipes`) | `""` |
| `DB_PATH` | SQLite database path | `data/recipes.db` |
| `SESSION_SECRET` | Key for encrypted `PrivateCookieJar` cookies | required in prod |
| `COOKIE_SECURE` | Set `false` only for local HTTP dev | `true` |
| `ADMIN_EMAIL` | Bootstrap admin email | — |
| `ADMIN_PASSWORD_HASH` | Bcrypt hash for bootstrap admin | — |
| `API_TOKEN` | Optional static bearer token | — |
| `GEMINI_API_KEY` | Optional Gemini AI key (can also be set in Admin Settings) | — |
| `OIDC_*` / `GOOGLE_*` | Optional SSO credentials (can also be configured in Admin Settings) | — |

> **Kubernetes note:** Because SQLite requires exclusive file access, always run a single replica with `strategy.type: Recreate`.

## First Steps
1. Open the app and sign in with your admin account (or OIDC/Google SSO).
2. Visit **Admin Panel → Site Settings** to configure branding (`site_title`, custom logo, accent color) and registration options.
3. Visit **Admin Panel → AI & Email** to configure your Gemini API key and SMTP welcome/test emails.
4. Visit **Settings** to set your default units, temperature unit, recipe privacy (`Private` or `Public`), and optional MFA.

## Installing as a PWA
RustRecipes supports home-screen installation on Android, iOS, and desktop browsers with offline read-only caching for recipes, shopping lists, meal plans, and thumbnails. Use the **Install App** button in **Settings** (when prompted by the browser) or your browser's "Add to Home Screen" menu.
