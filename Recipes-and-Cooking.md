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
- **Live Monitoring** — Connect via **Bluetooth** (default Passive BLE broadcast listening alongside the Combustion app), **Scan Nearby** (in-page MeatNet device list with signal quality), or **Live Stream** (remote viewing from a phone relay proxy or script via `/api/v1/combustion/live`).
- **Probe Settings Drawer** — Click **Settings** to access **Connect via Bluetooth (GATT)**, **Include Display / Booster (MeatNet)**, prediction mode, and SafeCook controls.
- **Smart Cook Controls** — Includes quick `°C`/`°F` unit toggle, Screen Wake Lock while connected, stale-reading warnings (>20s), multi-probe stream picker, pull target progress & rate-of-rise, rest/carryover timer, `sessionStorage` refresh persistence, and **All Sensors (T1–T8)** toggle.
- **Desktop Chrome Note** — Experimental `requestLEScan()` may reject the permission prompt on desktop Chrome; use **Bluetooth** (with **Settings → Connect via Bluetooth (GATT)** fallback if broadcasts are blocked) or **Live Stream** from your phone.
- **Cook Histories Tab** — Browse, search, view inline graphs, associate to recipes, or delete saved Combustion cooks.

## Organization, Sharing & Printing
- **Collections / Cookbooks** — Group recipes into custom collections (optionally shared with your household) and filter by collection pills on the home screen.
- **Grid vs. List View** — Toggle between photo cards and a dense list view on the home screen.
- **Sharing** — Share recipes directly with registered users, your household, or via 7-day read-only public links.
- **Print** — Clean `@media print` stylesheet hides navigation and controls for crisp printable recipe cards.
