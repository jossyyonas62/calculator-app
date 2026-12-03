# Calculator: Android app

The calculator page wrapped as an Android app with Capacitor.

## What you need
- Node.js 18 or newer
- Android Studio (includes the Android SDK and a phone emulator)

## Build steps
1. Unzip this folder and open a terminal inside it.
2. `npm install`
3. `npx cap add android`   (creates the `android/` project, run once)
4. `npx cap sync android`
5. `npx cap open android`  (opens Android Studio)
6. In Android Studio, press Run to test on an emulator or a USB-connected phone
   (turn on Developer options and USB debugging on the phone).

## Make an installable APK
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
Copy the APK to your phone and open it to install.

## Before publishing to Google Play
- Change `appId` in `capacitor.config.json` to your own, such as `com.yourname.calculator`,
  before running step 3.
- Build a signed release: Build > Generate Signed Bundle / APK > Android App Bundle.
- Replace the default icon: right-click `app/res` > New > Image Asset.

## Changing the calculator
Edit `www/index.html`, then run `npx cap sync android` and run the app again.
