# Money Tracker (Android)

A WebView wrapper around the Money Tracker page in `app/src/main/assets/index.html`.
Every push to `main` builds a signed APK in GitHub Actions (artifact: `money-tracker-apk`).
Builds use a throwaway debug key unless the repo secrets `KS_B64` (base64 keystore, alias `money`) and `KS_PASS` are set. With your own key set, new builds install over the old app without losing data.
