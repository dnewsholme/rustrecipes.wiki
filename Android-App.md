# RustRecipes Android App

The official native Android companion app for **RustRecipes** lives at:
**[https://github.com/dnewsholme/rustrecipes-android](https://github.com/dnewsholme/rustrecipes-android)**

It connects directly to any self-hosted RustRecipes HTTPS server (Android 8.0+ / API 26–36) and layers native Android capabilities on top of the live web app — so new UI features and recipes appear automatically without needing an APK update.

---

## Installation

1. Download the latest APK from [GitHub Releases](https://github.com/dnewsholme/rustrecipes-android/releases/latest).
   - **Recommended for automatic updates:** track the repository URL in **[Obtainium](https://obtainium.imranr.dev/)**.
2. On first launch, enter the HTTPS URL of your self-hosted RustRecipes instance.
3. Sign in with your local account, **Pocket ID / OIDC**, **Google OAuth**, or enable **Biometric Sign-In** in **Settings → Security**.

---

## Native Features

### Bluetooth LE & Combustion Predictive Thermometer
- Uses Android's native `BluetoothLeScanner` and `BluetoothGatt` stack instead of Chromium Web Bluetooth (avoiding Android 17 Web Bluetooth GATT hangs).
- **Automatic GATT Reconnect:** If a probe temporarily drops out of range during a cook, the app reconnects automatically with exponential backoff (`2s → 30s`, switching to passive `autoConnect` after attempt 3) and re-subscribes active notifications while keeping the foreground service alive.

### Live Cook Tracking & Alarms
- Foreground `connectedDevice` service with Android 16+ **Live Updates** status bar chips and multi-segment `Cook → Rest` progress.
- Lock-screen and Wear OS notification actions: **Mark Pulled**, **Mute Alarm**, **Snooze 2m**, and **Stop**.
- Dedicated high-priority alarm channel with looping alarm sound and vibration.

### Screen-Off Exact Cooking Timers
- `AlarmManager`-backed exact countdowns (`SCHEDULE_EXACT_ALARM`) that survive screen-off and device reboots (`BOOT_COMPLETED`).
- Themed amber countdown notifications with large at-a-glance timer text and **`+1m`**, **Mute**, and **Cancel** buttons.

### Hands-Free Cook Mode
- Keeps the screen awake during cooking.
- **Volume Up / Down** buttons flip between Cook Mode steps.
- Native **`SpeechRecognizer`** voice commands (`"next"`, `"previous"`, `"repeat"`, `"timer 5 minutes"`) and native **`TextToSpeech`** read-aloud.
- Haptic feedback on interactions.

### Offline Sync & Instant Supermarket Shopping Mode
- **WorkManager** periodically caches recipes, meal plans, and the shopping list in the background (**Settings → Android App**).
- If launching with poor or no mobile signal, a **4-second watchdog** automatically falls back to the cached offline web app, and the error overlay offers an **Open Shopping List (Offline)** shortcut.
- Offline shopping list edits queue locally and sync automatically once connectivity returns.

### Authentication & Hardware-Backed Biometrics
- **OIDC / Pocket ID / Google Login:** Opens a **Chrome Custom Tab** (`?mobile=1`) with full passkey support and returns a short-lived one-time code via `rustrecipes://auth/callback?code=...` to `/login/mobile-exchange`.
- **Biometric Sign-In:** Stores a revocable API token encrypted with a hybrid **Android Keystore RSA-2048 OAEP + AES-256-GCM** envelope bound to `BiometricPrompt.CryptoObject` (`BIOMETRIC_STRONG`). Legacy plaintext tokens are migrated automatically and removed.

### Android System Integration
- **Inbound Share Sheet:** Share recipe URLs, Combustion `.csv` probe logs, and cookbook/recipe **photos** straight into RustRecipes. Large images are automatically downscaled (`1600px` max, JPEG 85) and routed directly into Gemini Vision AI photo import.
- **Outbound Native Sharesheet:** Share recipe links and formatted shopping lists via Android's native Sharesheet.
- **Dynamic App Icon Shortcuts:** Long-press the app icon for static shortcuts (**Live Probe**, **Shopping**) plus dynamic shortcuts for **tonight's meal-plan recipe** and your **most recently viewed recipe**.
- **Deep-Links & Verified App Links:** Handles `rustrecipes://` URIs (recipes, timers, shopping list, meal plan, probe) and verified HTTPS App Links to open recipe pages directly in the app.
- **NFC Recipe Tags:** Read and write `rustrecipes://recipe/<slug>` NFC tags.
- **Camera, Print/PDF & Predictive Back:** Direct rear-camera capture for AI photo import, native Android Print/PDF export, Predictive Back gestures, edge-to-edge dynamic system bar theming, and built-in update checking.

---

## Self-Hosting Configuration

### OIDC / Pocket ID / Google Login
- Run an up-to-date RustRecipes server (includes `?mobile=1` Custom Tab handoff and `/login/mobile-exchange`).
- No extra Android redirect URIs need to be added to Pocket ID or Google OAuth.

### Verified HTTPS App Links (`/.well-known/assetlinks.json`)
To make links to your RustRecipes domain open straight in the app without a browser chooser:

1. Serve `https://<your-domain>/.well-known/assetlinks.json` (`Content-Type: application/json`) containing `package_name: "uk.co.dnewsholme.rustrecipes"` and the SHA-256 signing certificate fingerprint of your APK.
2. When building your own signed APK via CI, configure these repository secrets:
   - `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`
   - `ANDROID_APP_LINK_HOST` (e.g. `recipes.example.com`)
   - `ANDROID_APP_LINK_PATH_PREFIX` (defaults to `/recipe/`)
