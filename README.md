# Stack Tower — Android App (Capacitor)

Ready-to-build Capacitor project wrapping your Stack Tower HTML5 game into a native offline Android app (`.aab` / `.apk`) for Google Play.

## Project Files
- `www/index.html` — Mobile-ready game (full-screen portrait, notch safe-area padding, touch-friendly). Edit the `CONFIG` block at the top of `<script>` to tune gameplay.
- `index.html` — Original browser practice copy.
- `capacitor.config.json` — App name, package ID (`appId`), and `webDir` (`www`).
- `package.json` — Capacitor dependencies and helper scripts.
- `PRIVACY_POLICY.md` — Ready-to-host privacy policy template (required by Google Play).
- `assets/icon.png` — Play Store app icon (`512×512` PNG).
- `assets/feature-graphic.png` — Play Store feature graphic banner (`1024×500` PNG).

---

## Step 1: Customize Your App ID
Open `capacitor.config.json` and replace `com.yourname.stacktower` with a unique ID of your own (all lowercase, no spaces):
```json
"appId": "com.myname.stacktower",
"appName": "Stack Tower"
```
> **Important:** You cannot change `appId` after publishing on Google Play.

---

## Step 2: Generate the Android Project
Make sure **Node.js** and **Android Studio** are installed on your PC, then run inside this folder:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Whenever you edit `www/index.html` later, just run:
```bash
npx cap sync android
```

---

## Step 3: Set Target API Level 36 (Android 16)
Google Play requires **new apps and updates to target API level 36** (since August 31, 2026).

In Android Studio, open `android/variables.gradle` and verify:
```gradle
compileSdkVersion = 36
targetSdkVersion = 36
```
Also install the **Android 16 (API 36) SDK** in Android Studio under **Tools → SDK Manager** if it isn't installed yet.

---

## Step 4: Add Your App Icon & Test on Phone
1. Right-click `app` in Android Studio → **New → Image Asset** → choose `assets/icon.png` to generate all Android launcher icon sizes automatically.
2. Connect your Android phone (USB debugging on) or start an emulator and press **Run (`▶`)**.
3. Check sound, touch response, double-tap bomb skip, and screen sizing.

---

## Step 5: Build the Signed Play Store Bundle (`.aab`)
1. In Android Studio: **Build → Generate Signed App Bundle / APK**.
2. Choose **Android App Bundle** (`.aab`).
3. Click **Create new...** to make a `.jks` keystore file. **Back up the `.jks` file and passwords safely**—you need them for every future update.
4. Choose **release** build variant → Finish. Your file will be saved at `android/app/release/app-release.aab`.

---

## Step 6: Publish on Google Play Console
1. Create a developer account at [play.google.com/console](https://play.google.com/console) (**$25 USD one-time fee** + ID verification).
2. Host `PRIVACY_POLICY.md` publicly (free via **GitHub Pages** or **Google Sites**) and copy the link. Don't forget to replace `[Your Name]` and `[your-email@example.com]`.
3. Create your app in Play Console and upload:
   - App icon (`512×512` PNG)
   - Feature graphic (`1024×500` PNG)
   - At least **2 phone screenshots**
   - Content rating, Data Safety ("No data collected"), and Ads declaration ("No ads").
4. Upload `app-release.aab` to **Closed testing**.
5. For personal accounts created after Nov 13, 2023: keep **at least 12 real testers** (invite 15–20 to be safe) opted in continuously for **14 days**, then click **Apply for production**.
