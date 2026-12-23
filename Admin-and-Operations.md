# Admin & Operations

## Admin Panel Tabs
- **Overview** — System stats, SQLite version, and capabilities.
- **Users** — View user data ownership (recipes, cook logs, etc.) and manage accounts.
- **OIDC & Auth** — Configure OIDC, Google OAuth, SSO-only mode, registration toggle, and allowed signup domains.
- **AI & Email** — Configure Gemini API key, fetch live model list, test the selected model, configure SMTP (`PLAIN`/`LOGIN`), and enable branded welcome emails.
- **Site Settings** — Configure `site_title`, custom logo URL/upload, default theme accent color, maintenance banner, runtime log level, upload/thumbnail settings, CORS origins, and rate limits.
- **Logs** — Live application logs and persistent Audit Trail (oldest at top, newest at bottom).
- **Exports & Backups** — On-demand SQLite backups and full recipe ZIP export/import.
- **Scheduled Jobs** — Manage all 14 background jobs grouped by category (`Recipes & AI`, `Media & Images`, `Cooking`, `System & Security`) with status/category filter pills, search, aligned card actions, and expandable run history logs:
  - `sqlite_backup` (includes `PRAGMA integrity_check` verification and retention pruning), `sqlite_optimize`, `expired_token_cleanup`, `audit_log_prune`, `job_log_prune`
  - `thumbnail_backfill` (**Rebuild All**), `external_image_cache`, `orphaned_upload_cleanup`
  - `recipe_entity_cleanup`, `recipe_intro_cleanup`, `recipe_nutrition_backfill` (**Recalculate All** via `?force=true`), `recipe_tag_backfill`, `aisle_backfill`
  - `cook_log_merge` (hourly auto-linking of unassigned Combustion probe cooks to nearby Meal Plan logs)
- **MCP Server** — View the dynamically counted **38 MCP tools**, client config snippet, connected OAuth 2.1 clients, and persistent MCP activity logs.
- **About** — Build-time component and version summary.

## Gemini Integration Details
- API keys are sent in the **`x-goog-api-key`** header (never in URL query strings, preventing leakage in logs/errors).
- Models supporting `thinkingLevel` (`gemini-3*`, `gemini-4*`, `helium`, `hydrogen`, `carbon`, `neon`) automatically use `thinkingLevel: "LOW"` for fast, low-cost extraction with fallback if rejected.
- Timeouts: `60s` for key test & nutrition estimates, `90s` for recipe extraction.

## Branded Emails
Welcome emails and SMTP test messages use the built-in **Modern Slate Kitchen** HTML template branded with your configured `site_title`.
