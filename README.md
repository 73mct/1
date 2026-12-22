# Replay — Mobile Backtesting (MVP 0.1.1)

A mobile-first, local-only historical backtesting prototype built around Lightweight Charts 5 and a streaming Exness tick-CSV importer.

## Build an Android APK with GitHub Actions

1. Upload the contents of this project to a GitHub repository (not the ZIP as a single file). Extract the ZIP first, then upload the files and folders inside `XAUUSD-Backtest-Mobile`.
2. In the repository, open **Actions** and enable workflows if GitHub asks.
3. Select **Build Replay Android APK** and press **Run workflow**. You can also push a commit to `main` or `master` to trigger it.
4. Wait for the workflow to finish with a green check.
5. Open the completed workflow run, scroll to **Artifacts**, and download `Replay-Backtesting-Android-APK`.
6. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
7. Transfer `app-debug.apk` to your Android phone, open it, and allow installation from that source if Android asks.

This workflow builds a debug APK for testing. It is not a Play Store release or a signed production build.

## Run locally

Requires Node.js 20+ and npm.

```bash
npm install
npm run dev
```

## CSV format

Expected columns include a timestamp or date/time field, `Bid`, and `Ask`. A symbol column is optional. Keep the original Exness CSV export; do not convert it to OHLC first if tick replay fidelity is important.

## Current MVP limitations

- Current chart replay is one-minute candle replay. Raw ticks are preserved for the next tick-replay stage.
- Buy/Sell currently create basic open trade records using candle close plus/minus average spread. This is not yet a full broker simulation: exits, SL/TP, margin, commission, slippage and tick-by-tick fills remain to be implemented and tested.
- Full journal analytics and screenshot workflow are not yet implemented.
- Browser/Android storage quotas vary. Keep a backup of original CSV files.

## Privacy

No account or server is required. Imported market data, sessions and trade records are stored locally on the device. Clearing app data can erase them; export/backup functionality remains a required milestone.
