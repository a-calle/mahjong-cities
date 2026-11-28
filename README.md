# Mahjong Cities (Android)

Capacitor wrapper around the web game in `www/index.html`.

- Package: `com.educacc.mahjongcities` (cannot change after the first Play upload).
- CI (`Build Android AAB`) builds the signed AAB (branch `release-aab`) and a free APK (release `apk-latest`).
- Repo secrets: KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS.
- Repo variable ADMOB_APP_ID (optional; defaults to the Mahjong Cities AdMob app id). Real ad unit ids go in `www/index.html` (`AD_IDS`, set `ADS_TEST=false`).
- Premium: in-app product id `premium` (one-time, EUR 2.99).
