# BitAnime.pro v81.0 — Native Android Build

This repository builds the direct native Android Gradle project from the sanitized v81.0 source archive.

## v81.0 project details

- Application ID: `com.bitanime.pro`
- Version name: `81.0`
- Version code: `85` (as declared in the supplied project)
- Android Gradle Plugin: 8.7.3
- Gradle: 8.11.1
- Java: 17
- Android SDK: 35
- Media3 ExoPlayer: 1.4.1
- LibVLC: 3.6.0
- Hybrid native MX-style player implementation

## Build

1. Upload `BitAnime-Pro-v81.0-Android-Source-Sanitized.zip` to the repository root on the `main` branch.
2. GitHub Actions verifies the source archive checksum and the v81.0 project files.
3. The workflow compiles the Debug APK, checks its signature and verifies the package/version.
4. Download `BitAnime-Pro-v81.0-APK` from the successful workflow run's Artifacts.

The sanitized public source archive intentionally excludes the private release keystore and signing notes. The workflow creates a Debug-signed APK only. It also excludes old Kotlin JDK7/JDK8 compatibility artifacts that can duplicate classes with the LibVLC dependency.

Playback of individual codecs still depends on the supplied file and the device's available decoders; the build process itself cannot guarantee that every media format plays on every phone.
