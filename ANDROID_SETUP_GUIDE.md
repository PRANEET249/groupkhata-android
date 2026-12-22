# GroupKhata Android App — Quick Setup Guide (VS Code + Android Studio)

## 1. Install Dependencies & Generate the Android Project

Open this `groupkhata-android` folder in VS Code, open the Terminal, and run:

```bash
npm install
npx cap add android
npx cap sync android
```

## 2. Add Your AdMob App ID to AndroidManifest.xml

Open `android/app/src/main/AndroidManifest.xml` and add this `<meta-data>` tag inside `<application ...>` right before `</application>`:

```xml
<meta-data
  android:name="com.google.android.gms.ads.APPLICATION_ID"
  android:value="ca-app-pub-8348251373253280~9996528959"
/>
```

- **While testing:** Use Google's sample Android App ID above (`ca-app-pub-8348251373253280~9996528959`).
- **Before Play Store release:** Replace it with your real AdMob App ID from **AdMob Console -> Apps -> App settings**.

## 3. Deploy Free Privacy Policy & app-ads.txt to Firebase Hosting

Run these commands once from this folder to publish `https://groupkhata-ab30a.web.app`:

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

Verify in your browser:

- `https://groupkhata-ab30a.web.app` (Developer Website URL for Google Play Console)
- `https://groupkhata-ab30a.web.app/app-ads.txt` (Auto-verified by Google AdMob)
- `https://groupkhata-ab30a.web.app/privacy.html` (Privacy Policy URL for Google Play Console)

## 4. Test on Your Phone in Android Studio

```bash
npx cap sync android
npx cap open android
```

Connect your Android phone via USB (with USB Debugging enabled) and click **Run** in Android Studio.

- Confirm Firebase login, Member View tab, Dark Mode, native Excel CSV Share, and the Google Test AdMob Banner at the bottom.

## 5. Switch to Live AdMob IDs & Build Release .aab

1. In `www/index.html`, set `LIVE_BANNER_ID` to your real AdMob Banner Ad Unit ID and change `USE_TEST_ADS: false`.
2. In `android/app/src/main/AndroidManifest.xml`, swap in your real AdMob App ID.
3. Run `npx cap sync android` in VS Code.
4. In Android Studio, click **Build -> Generate Signed App Bundle / APK -> Android App Bundle (.aab)**.
