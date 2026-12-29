<div align="center">

<img src="DeepX-Jarvis-Thumbnail.png" alt="DeepX Jarvis v4.7.0" width="420" />

# DeepX Jarvis (`v4.7.0`)

**Live 3D Voice & Screen AI Companion for Android (8.0+)**

[![Download APK](https://img.shields.io/badge/Download-DeepX--Jarvis--v4.7.0.apk-00D8FF?style=for-the-badge&logo=android&logoColor=060C1A)](https://github.com/Dipeshkrydv/deepx-jarvis-releases/releases/download/v4.7.0/DeepX-Jarvis-v4.7.0.apk)

</div>

> This repository hosts **only the official APK download and install guide**.

---

## Download
- **Latest APK (`10.64 MB`):** [DeepX-Jarvis-v4.7.0.apk](https://github.com/Dipeshkrydv/deepx-jarvis-releases/releases/download/v4.7.0/DeepX-Jarvis-v4.7.0.apk)
- **All Releases:** [Releases page](https://github.com/Dipeshkrydv/deepx-jarvis-releases/releases)
- **Requirements:** Android `8.0+` (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`)
- **SHA-256:** `e2caa1f0fc4ce4b1ac2b945aa349e96de1772362b089cb66aa10c71c7394bad0`

---

## Simple Install / Update Guide

1. Tap **[DeepX-Jarvis-v4.7.0.apk](https://github.com/Dipeshkrydv/deepx-jarvis-releases/releases/download/v4.7.0/DeepX-Jarvis-v4.7.0.apk)** to download it.
2. **Updating from `v4.6.3`?** Just tap the downloaded APK and choose **Update** (your API key and settings stay intact). *(Coming from an older `v3.x` build? Uninstall the old app first.)*
3. Allow **Install unknown apps** if asked, then tap **Install**.
4. Open **DeepX**, allow the **4 simple permissions** (**Screen Control**, **Floating Overlay**, **Microphone**, **Notifications**), paste your free **Gemini API key** (from `aistudio.google.com`), and start talking!

---

## How to Enable Screen Control (Android 13–16)
In `v4.7.0`, DeepX fixes Android 12–16 Accessibility binding (`exported="true"`), auto-hides its floating overlay while you are in Settings, and removes all unnecessary Call / SMS / Contacts / Storage / Notification Listener permissions.

If Android still shows **"Restricted setting"** on a sideloaded APK (Android's OS rule for browser/WhatsApp APK installs):

1. In DeepX, tap **Screen Control (Accessibility)** → tap **Deepx Screen Control** *(on Oppo/Realme/OnePlus: Settings → Additional settings → Accessibility → Downloaded apps)*.
2. Tap it **once** → Android shows **"Restricted setting"** (Android 13–14) or **"App was denied access"** (Android 15–16) → tap **OK / Close**. *(This unlocks the hidden `⋮` menu in App Info!)*
3. Return to DeepX — the unlock popup opens automatically! Tap **Open App Info (⋮)** → tap **`⋮` (top right)** → **Allow restricted settings** → confirm your PIN/fingerprint.
4. Go back to **Screen Control → Deepx Screen Control** and toggle it **ON**.

*(On Android 15/16 phones where the manufacturer completely removed `⋮`, uninstall DeepX, install **APKMirror Installer** or **SAI — Split APKs Installer** from Google Play, and install `DeepX-Jarvis-v4.7.0.apk` through it.)*

---

## If Google Play Protect Blocks the Install
Because any sideloaded APK with Screen Control (Accessibility) can trigger Play Protect:

1. End any active phone / WhatsApp / Telegram calls and stop DeepX Live Voice.
2. Open **Google Play Store → Profile icon (top right) → Play Protect → Settings gear**.
3. Temporarily turn off **Scan apps with Play Protect**.
4. Install **`DeepX-Jarvis-v4.7.0.apk`**, then turn **Scan apps with Play Protect** back **ON**.

---

## What's New in `v4.7.0`
- **Fixed Accessibility (Screen Control) on Android 12–16:** `android:exported="true"` on `SkydiveAccessibilityService`, auto-hide floating overlay when opening Settings (prevents tapjacking switch blocks), deep-link to Deepx Screen Control, and automatic Restricted Setting unlock helper.
- **Simple 4-Permission Setup:** Removed Phone Calls, Direct SMS, Contacts, All Files/Storage, Write Settings, DND, Battery Optimization, and Notification Reader permissions — keeping only **Screen Control**, **Floating Overlay**, **Microphone**, and **Notifications**.
- **Built-In Update Checker:** Automatic update banner on Home & **Check Updates** button in Settings → Permissions so everyone gets notified when future releases drop.
