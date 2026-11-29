# BitAnime.pro v74.0 — Direct Native Android Build

This repository builds the direct native Android Gradle project from the supplied v74.0 source archive.

## v74 project

- Application ID: `com.bitanime.pro`
- Version: `74.0` (versionCode 74)
- Android Gradle Plugin 8.7.3 / Gradle 8.11.1 / Java 17
- Android compile/target SDK 35
- AndroidX Media3 ExoPlayer 1.4.1
- LibVLC 3.6.0
- MX-style hybrid player implementation: `BitAnimeHybridPlayer.java`

## Build v74.0

1. Upload `BitAnime_Pro_v74_0_Android_Gradle_Local_Ready_Sanitized.zip` to the repository root on `main`.
2. GitHub Actions verifies the archive SHA-256 and extracts the included native `android/` project.
3. The workflow builds the installable Debug APK and verifies package `com.bitanime.pro`, versionCode 74 / versionName 74.0, and APK signature.
4. Download `BitAnime-Pro-v74.0-APK` from the successful workflow run's Artifacts.

The public source archive excludes the private release keystore and signing notes. Only a Debug APK is built by this workflow; no private signing credentials are committed to the repository.

Actual codec playback can still depend on file integrity, the device decoder, and codec support in the bundled/player engine.
