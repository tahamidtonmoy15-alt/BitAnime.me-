# Build & Install — BitAnime Pro v106.0 (Build 106)

## GitHub Actions
1. Upload this source ZIP to the repository root.
2. Confirm `.github/workflows/build-v106-apk.yml` is present.
3. The v106 ZIP push starts **Build & Publish BitAnime Pro v106.0 Android APK + OTA Release** automatically; it can also be started manually from Actions.

GitHub Actions sets up Java 17, Gradle 8.11.1 and Android SDK 35; it does not require `gradle-wrapper.jar`.

## Signing and data preservation
- Debug APK uses the temporary debug certificate and cannot update a Release-signed installation in place.
- To update without uninstalling, configure `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, and `KEY_PASSWORD` as protected GitHub repository Actions secrets using the exact original release keystore.
- Do not upload keystores or signing passwords into a public repository.

## Poster quality
The app requests the largest known official poster variant from AniList, MyAnimeList and supported poster providers, then falls back to the correct season-specific placeholder rather than reusing Season 1 artwork. Provider availability varies; not every title has a genuine 4K cover.
