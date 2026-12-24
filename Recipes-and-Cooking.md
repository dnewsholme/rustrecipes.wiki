# Recipes & Cooking

## Creating & Editing Recipes
- Supports Markdown directions with stage headings (`##`), structured ingredients, cover images, YouTube video links, Combustion Inc. CSV graphs, and tags.
- **Default Privacy** — Set `Private` or `Public` in **Settings**; applies to new recipes as well as URL, AI Photo, and Paprika imports.
- **Estimate Nutrition (AI)** — Click **Estimate Nutrition** in the recipe editor to compute per-serving calories, protein, carbs, fat, fiber, sugar, and sodium via Gemini.
- **Version History & Diff** — Every save snapshots the previous version (latest 25 kept per recipe). Use **History → Diff** on any recipe to inspect title/ingredient/instruction changes and **Restore** if needed.

## Importing Recipes
Open **Import Recipe** from the toolbar:
- **Website URL** — Scrapes JSON-LD/schema.org recipes and YouTube descriptions.
- **AI Photo (Gemini Vision)** — Uses two dedicated buttons:
  - **Take Photo** (`capture="environment"`) to launch the rear camera directly on mobile.
  - **Choose Image** to select an existing photo from the gallery.
  - Shows a live spinner, animated progress bar, stage messages, and elapsed timer while Gemini processes the image.
- **Paprika Export** — Import `.paprikarecipes` / `.zip` archives.

## Cook Mode & Multi-Timer
- **Cook Mode** provides step-by-step navigation with keyboard arrows (`←` / `→` / `Esc`), optional Wake Lock, and scaled ingredient checkboxes.
- **Smart Duration Detection** — Automatically detects simple and compound times in steps (e.g. `2hrs 30mins`, `1 hour and 15 minutes`, `1h 20m 30s`, `45 seconds`, `1.5 hours`).
- **Concurrent Timers** — Run multiple named timers side by side; timers ≥ 1 hour format as `H:MM:SS`.

## Combustion Inc. Live Probe & Cook History
Open **Probe** (`/combustion`) from the sidebar or mobile bottom bar:
- **Live Monitoring** — **Bluetooth / Pair New** tries **GATT** first on all platforms for full SafeCook, settings, device info, and historic log sync support; on Android it automatically falls back to **Passive BLE** if GATT is unavailable. You can also use **Scan Nearby** (Android main row, experimental under Settings on desktop) or **Live Stream** (remote viewing from a phone relay proxy or script via `/api/v1/combustion/live`).
- **Automatic Historic Log Catch-Up** — Automatically downloads missing onboard probe records over GATT UART (`0x03`/`0x04`) when a gap (≥20s or >5 sequence numbers) occurs after disconnecting or sleeping. Manual **Catch Up / Sync Logs** is also available under **Settings → Connection & Info**.
- **Probe Telemetry & Safety** — Live **SafeCook** status banner and star marker on the chart when **Safe** is reached, binary **Battery** status (`OK` / `Low`), **Overheating Sensors (`T1–T8`)** warning banner, Probe # / Color ID, Error mode alert, explicit **GATT Connected / Connecting / Reconnecting / Disconnected** state badge, plus Device Info (`0x180A`: Serial, HW/FW) and Session ID / Sample Period.
- **Simplified Settings Drawer** — Compact header with **All Sensors (T1–T8)** moved inside **Settings → Cook Config** (alongside quick pull presets, Prediction, SafeCook) and **Connection & Info** (GATT connect/reconnect, Sync Logs, MeatNet toggle, Device Info).
- **Smart Cook Controls** — Quick `°C`/`°F` unit toggle, Screen Wake Lock while connected, stale-reading warnings (>20s), live temp in the browser tab title, multi-probe stream picker, quick **Mark Pulled / Rest** inside the Pull card, rest/carryover timer, `sessionStorage` refresh persistence, confirm before **Discard**, collapsible **`+ Note / Rating`** above **End & Save Cook**, and **All Sensors (T1–T8)** toggle.
- **Unassigned History & Cook Notes** — Ending a cook with no recipe selected saves it to **Unassigned History**. From **Cook Histories**, filter by `All | Unassigned`, edit star ratings and notes inline, view graphs, delete entries, or **move** a cook to any recipe without duplicating it.

### Android Companion App (`rustrecipes-android`)
For reliable **native Android `BluetoothGatt`**, screen-off background cooking, and **Android 16+ Live Updates** (status bar pill showing core temp & predicted ETA), install the companion app from https://github.com/dnewsholme/rustrecipes-android/releases (or add the repo to **Obtainium** for automatic updates):
- Prompts for your self-hosted HTTPS RustRecipes URL on first launch (changeable anytime under **Probe → Settings → Connection & Info → Server URL**).
- Uses native Android `BluetoothGatt` and `BluetoothLeScanner` automatically for both **Bluetooth** and **Scan Nearby** (bypassing Chromium's Android 17 Web Bluetooth bug).
- Loads the live web UI directly from your server, so frontend/recipe/chart updates deploy automatically without updating the APK.

## Cooking History, Insights & Customizable Layout
- **Cooking History (`/history`)** — Lists every past cooked recipe with date & time, `All | With Probe | Unassigned` filters, inline ratings/notes, and expandable Combustion charts.
- **Insights & Fun Stats Tab** — Current & longest streaks, favorite day/time, highest peak temp, biggest carryover, weekday/month charts, rating distribution, Combustion telemetry averages, and **Nutrition Snapshot** (per-serving calorie & macro averages).
- **Auto-Link Probe Cooks** — Hourly scheduled job (`cook_log_merge` in **Admin → Scheduled Jobs**) automatically matches unassigned probe cooks to nearby Meal Plan logs within 12 hours by timestamp and merges them without duplicates.
- **Tabbed Settings & Navigation Customization** — Open **Settings → Layout** to hide unused sections, reorder the desktop sidebar via drag-and-drop or `↑`/`↓`, customize the mobile bottom bar shortcuts, or reset layout to defaults (synced to your account via `user_preferences`).

## Organization, Sharing & Printing
- **Collections / Cookbooks** — Group recipes into custom collections (optionally shared with your household) and filter by collection pills on the home screen.
- **Grid vs. List View** — Toggle between photo cards and a dense list view on the home screen.
- **Sharing** — Share recipes directly with registered users, your household, or via 7-day read-only public links.
- **Print** — Clean `@media print` stylesheet hides navigation and controls for crisp printable recipe cards.
