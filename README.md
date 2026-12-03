# AutoScalp AI — Android project

## Build APK in GitHub (4 simple steps)
1. Create a GitHub account and a new **public or private** repository named `AutoScalpAndroid`.
2. Extract this ZIP, then upload the **contents** of this folder to the repository (keep `.github/workflows/build-apk.yml`).
3. Open the repository's **Actions** tab. Select **Build Android APK** and press **Run workflow** (or wait for the first push build).
4. Open the completed workflow run, scroll to **Artifacts**, download `AutoScalp-AI-APK`, extract it, then install `app-debug.apk` on Android. Allow install from this source if Android asks.

## Current build scope and important limitations
- Native Android app; requests public Bybit V5 market data directly from the phone. No API key is needed.
- It checks the 100 highest 24-hour turnover symbols in each of Spot, Linear and Inverse categories to reduce API load; it does **not** yet process every listed instrument.
- Signals are generated from 1-minute OHLCV rules. This first mobile build does not yet include independently aggregated 5m/15m confirmation, Telegram alerts, persistent background scanning while Android kills the app, or XAUUSD broker data.
- 30-minute repeat scanning runs while the app process remains alive. Android battery restrictions may pause it in the background.
- Score is a rule-confluence score, not a measured win rate or probability. Paper-test before risking money. Signal-only; it never places trades.
