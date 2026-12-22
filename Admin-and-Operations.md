# Admin & Operations

## Admin Panel Tabs
- **Overview** — System stats, SQLite version, and capabilities.
- **Users** — View user data ownership (recipes, cook logs, etc.) and manage accounts.
- **OIDC & Auth** — Configure OIDC, Google OAuth, SSO-only mode, registration toggle, and allowed signup domains.
- **AI & Email** — Configure Gemini API key, fetch live model list, test the selected model, configure SMTP (`PLAIN`/`LOGIN`), and enable branded welcome emails.
- **Site Settings** — Configure `site_title`, custom logo URL/upload, default theme accent color, maintenance banner, runtime log level, upload/thumbnail settings, CORS origins, and rate limits.
- **Logs** — Live application logs and persistent Audit Trail (oldest at top, newest at bottom).
- **Exports & Backups** — On-demand SQLite backups and full recipe ZIP export/import.
- **Scheduled Jobs** — Manage cron-like background jobs (backups, thumbnail backfill, HTML entity cleanup) with filtering and manual run feedback.
- **MCP Server** — View connected OAuth 2.1 clients and MCP activity logs.
- **About** — Build-time component and version summary.

## Gemini Integration Details
- API keys are sent in the **`x-goog-api-key`** header (never in URL query strings, preventing leakage in logs/errors).
- Models supporting `thinkingLevel` (`gemini-3*`, `gemini-4*`, `helium`, `hydrogen`, `carbon`, `neon`) automatically use `thinkingLevel: "LOW"` for fast, low-cost extraction with fallback if rejected.
- Timeouts: `60s` for key test & nutrition estimates, `90s` for recipe extraction.

## Branded Emails
Welcome emails and SMTP test messages use the built-in **Modern Slate Kitchen** HTML template branded with your configured `site_title`.
