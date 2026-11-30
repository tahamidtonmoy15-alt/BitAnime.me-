# BitAnime.pro v82.0 — Player & UI Update

This repository builds BitAnime v82.0 from the verified v81 native Android source archive, applying the v82 player, layout and metadata corrections during CI.

## v82.0 updates
- MX-style player with left-side system volume and right-side screen brightness gestures.
- Separate Play, Pause and Stop controls in the mini-player.
- Removes the premature placeholder overlay and extra edge chevron from native playback.
- Broader LibVLC-first routing for containers/codecs outside Media3's supported baseline, with Media3 retained as fallback.
- Vector splash mark, improved hero artwork framing, and mobile fixes for search, trailer tabs and episode action labels.
- Hindi Dub labels are no longer inferred from year or franchise alone; a title-specific evidence check or user confirmation is required.
- Preserves the existing automatic seasonal/new-release sync.

## Android package
- Application ID: `com.bitanime.pro`
- Version: `82.0`
- Version code: `86`
- Java 17, Gradle 8.11.1, Android SDK 35
- LibVLC 3.6.0 + Media3 ExoPlayer 1.4.1

## Build
The workflow verifies the v81 source archive SHA-256, applies `scripts/patch_v82.py.gz.b64`, builds and signature-checks the Debug APK, and uploads `BitAnime-Pro-v82.0-APK` as an artifact.

Playback coverage depends on each file's codec, DRM, and the decoders available on the device. The build cannot promise every codec on every Android phone. This Debug APK is not a Play Store release.
