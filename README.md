<p align="center"><img src="docs/icon.png" width="160" alt="PrismKey icon"></p>

# PrismKey (Android)

A floating **Glassmorphism** Android keyboard built with **Kotlin + Jetpack Compose**, featuring English & Myanmar Unicode layouts and daily productivity tools.

## How to Build APK via GitHub Actions
1. Unzip `PrismKey-Android.zip` and upload all files (including the `.github` folder) to your GitHub repository's `main` branch.
2. Open the **Actions** tab on GitHub — **Build PrismKey APK** runs automatically.
3. Download **PrismKey-APK** from the Artifacts section and install `app-debug.apk`.

## Design & Controls (v1.1)
- Keyboard UI follows the glass mockup: AI badge, Text Preview pill (EN⇄MM), suggestion chips + emoji, shortcut row, round glass keys, glowing shift, drag handle.
- Open the **PrismKey** app → live preview + controls: width, key height, key spacing, roundness, text size, one-handed Left/Center/Right, bottom margin, theme (Smoke/Light/Night), glass opacity, background blur, show/hide rows, haptic strength, click sound.
- Mic button uses the system speech recogniser (EN / my-MM).
