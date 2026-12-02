# BitAnime Pro v106.0 (Build 106) — Clean Posters & True Watch Order

## Android package
- Application ID: `com.bitanime.pro`
- Version name/code: `106.0` / `106`
- minSdk / compileSdk / targetSdk: `23` / `35` / `35`
- Java 17, Gradle 8.11.1, Android SDK 35
- LibVLC 3.6.0 + Media3 ExoPlayer 1.4.1

## v106.0 fixes
- Fixes the GitHub Actions source extraction path so the uploaded v106 ZIP is actually used for the build.
- Removes Season 1 poster reuse for Season 2+ when a season has no verified poster.
- Suppresses duplicate season posters while exact AniList/MAL poster recovery runs.
- Makes Watch Order visible from the Anime Details action row.
- Escapes dynamic Watch Order text, constrains long labels, and uses a labelled per-season fallback poster.
- Fits posters without forced zoom/cropping and adds safe bottom clearance for the floating dock.
- Preserves the local anime library, episodes, watch history, vault/player bridge, and OTA safeguards.

Poster sources return the highest official size available from their provider. A true 4K file is not guaranteed for every anime because providers do not publish every cover at 4K.

## Build
Upload `BITANIME_v106_0_Clean4K_Source_Safe_GitHub_FIXED.zip` to the repository root. The repository workflow `.github/workflows/build-v106-apk.yml` runs automatically when that v106 ZIP is committed; it can also be started manually from Actions.
The workflow produces a Debug APK every run. It produces a Release-signed APK only when all four signing secrets and the original protected keystore are configured.
