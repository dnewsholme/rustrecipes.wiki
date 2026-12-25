# RustRecipes Wiki

**RustRecipes** is a self-hosted recipe manager, meal planner, and shopping list built with **Rust (Axum + SQLite)** and **React (Vite + TypeScript)**.

## Key Features
- **Recipe Management** — Structured ingredients & steps, unit/temperature conversions, baker's percentages, nutrition estimates (Gemini AI), version history with inline diffs, printable layout, and smart collections/cookbooks.
- **Imports** — Website/JSON-LD, YouTube, Paprika archives, and **Gemini Vision AI photo import** (with mobile rear-camera capture and progress tracking).
- **Cook Mode & Multi-Timer** — Step-by-step view with Wake Lock, keyboard navigation, concurrent named timers, and compound duration detection (e.g. `2hrs 30mins`, `1h 15m 30s`).
- **Meal Planning & Shopping** — Drag-and-drop weekly grid, **Cooking History & Insights** (12-week heatmap, streaks, telemetry averages, quick-log, CSV export), **Household sharing**, and customizable supermarket aisle order.
- **Authentication & Security** — Local passwords, Passkeys (WebAuthn), OIDC (Pocket ID), Google OAuth, **TOTP MFA** (enforced on both local and SSO logins), Linked Accounts, SSO-only mode, registration control, and Active Session management.
- **Native Android App** — Official companion app with native Bluetooth LE (Combustion probe + auto-reconnect), Live Updates, screen-off exact timers, hands-free voice/TTS, Keystore biometric sign-in, offline background sync, dynamic shortcuts, and share-sheet photo import.
- **Branding & Themes** — Custom `site_title`, custom logo upload/URL, dark/light mode, and 7 theme accent colors (Amber, Emerald, Teal, Blue, Violet, Rose, Orange).
- **MCP Server & API** — Full REST API with OpenAPI/Swagger UI and OAuth 2.1 **MCP** integration for AI clients.
- **PWA** — Installable progressive web app with offline read-only cache and share-target support.

## Documentation
- [[Getting Started|Getting-Started]]
- [[Authentication & Security|Authentication-and-Security]]
- [[Recipes & Cooking|Recipes-and-Cooking]]
- [[Meal Planning & Shopping|Meal-Planning-and-Shopping]]
- [[Android App|Android-App]]
- [[Admin & Operations|Admin-and-Operations]]
- [[Development & Testing|Development-and-Testing]]