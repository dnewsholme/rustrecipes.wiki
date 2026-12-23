# Meal Planning & Shopping

## Weekly Meal Planner
- Drag-and-drop meals across days of the week (configurable Monday/Sunday start in **Settings**).
- Supports both saved recipes and manual text entries (e.g. *"Burger Night"*).
- Supports batch multipliers (`1×`, `2×`, `3×`), **Suggest Week** auto-fill for empty days, **Clear Done** to remove completed meals, and **Shop Unchecked** / **Shop All** ingredient transfer to the shopping list.
- Shows per-day nutrition badges (`kcal · g P`) and a **Weekly Nutrition** summary bar (`Avg kcal/meal`, `Total kcal`, `Protein`, `Carbs`, `Fat`).
- Full Cook Stats, Streaks & Nutrition Insights now live on the **Cooking History** page (`/history`).

## Recently Made (Cook Log)
- Ticking a planned meal as made automatically logs a cook entry (deduplicated within 12 hours); unticking it removes that auto-logged entry (preserving any entry that already has a rating or attached Combustion telemetry).
- **Recently Made** updates immediately upon ticking and includes a trash icon on each row to delete entries directly.

## Household Sharing
- Create or join a household via invite code (or add registered users by email in **Settings**).
- Household members share the same **Meal Plan** and **Shopping List** automatically under a shared scope (`hh_<uuid>`).
- Recipes and Collections can also be shared with your household.

## Shopping List
- Combines duplicate ingredients across recipes and supports toggling **Metric / Imperial**.
- **Pantry Exclusion** — Exclude spices and custom pantry staples configured in **Settings**.
- **Custom Aisle Order** — Click **Aisle Order** to reorder supermarket aisles (`↑`/`↓`) to match your local store layout; overrides and order persist server-side.
