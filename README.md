# BitAnime.pro v71.0 — Direct Native Android Build

This repository builds the direct native Android Gradle project from v71.0. It does not use the older v70 Capacitor workflow or native patch script.

## v71 project

- Application ID: `com.bitanime.pro`
- Version: `71.0` (versionCode 71)
- Android Gradle Plugin 8.7.3 / Gradle 8.11.1 / Java 17
- Android compile/target SDK 35
- AndroidX Media3 ExoPlayer 1.4.1
- LibVLC 3.6.0
- In-app player and WebView assets in the supplied Android project

Actual codec playback can still depend on the video codecs, file integrity, and the phone's decoder support.

## Build v71.0

1. Upload `BitAnime-Pro-v71.0-Android-Source-Sanitized.zip` to the repository root on `main`.
2. GitHub Actions verifies its SHA-256 and extracts the included `android/` project.
3. The workflow builds and verifies `com.bitanime.pro`, versionCode 71 / versionName 71.0.
4. Download `BitAnime-Pro-v71.0-APK` from the successful workflow run's Artifacts.

The workflow creates an installable Debug-signed APK. The private release keystore and signing credentials are intentionally excluded from the source archive and must not be committed to this public repository.
