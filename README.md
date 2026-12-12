# AquaCheck AI - Smart Water Quality Analyzer

Android app (Capacitor) wrapping the AquaCheck AI web app in `www/index.html`.
Sensor data is DEMO (simulated) until ESP32 BLE is integrated.

## Get the APK from GitHub (no Android Studio needed)
1. Create a new GitHub repository and upload everything in this folder (keep the `.github` folder).
2. Open the repo > Actions tab > "Build Android APK" > Run workflow (it also runs on every push to main).
3. When it finishes, open the run and download the `AquaCheck-AI-apk` artifact. Unzip it to get `app-debug.apk`.
4. Copy the APK to your phone and install it (allow "Install unknown apps").

## Build locally instead
```
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Edit the app
Change `www/index.html`, push to GitHub, and the workflow builds a new APK.

## Next step: real ESP32 BLE
Add a Capacitor BLE plugin (e.g. `@capacitor-community/bluetooth-le`), request Bluetooth permissions, and replace the simulated `Device` object in `www/index.html` with BLE calls that read pH, TDS and turbidity from your ESP32 service.
