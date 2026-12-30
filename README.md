# Ellyns Fashions Manager

An offline-first Android app for the Ellyns Fashions clothing boutique in Bweyale, Uganda.

## Features
- Record sales and customer/transaction details
- Track clothing stock, variants, quantities, costs and selling prices
- Record operating expenses
- Dashboard and simple reports in UGX
- Export CSV and create/restore JSON backups
- Local on-device storage; no account or internet connection required

## Build an APK
GitHub Actions is configured to build a debug APK on every push to `main`, or when manually started.

1. Open the **Actions** tab in this repository.
2. Select **Build Ellyns Fashions APK**.
3. Open the latest completed workflow run.
4. Under **Artifacts**, download `Ellyns-Fashions-Manager-APK`.
5. Extract the ZIP and install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that source.

The APK is a debug build for direct testing, not a Play Store release. Keep backups of business records using the Reports tab. Data is stored locally on the phone and is not automatically synced.

## App identity
- Name: Ellyns Fashions Manager
- Slogan: LOOK GOOD. SPEND SMART.
- Currency: UGX
- Minimum Android: Android 6.0 (API 23)
