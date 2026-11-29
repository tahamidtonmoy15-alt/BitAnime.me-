# BitAnime.pro v70.0 — Android

This repository builds the exact BitAnime v70.0 Android source package.

## v70 native player

- **HW:** AndroidX Media3 ExoPlayer 1.4.1
- **SW:** LibVLC 3.6.0 / FFmpeg
- **HW+:** LibVLC hardware accelerated playback
- TextureView-based native playback and decoder fallback
- Android Storage Access Framework (content URI) local video access
- Dark Android launch appearance (#060709)

Codec support depends on the file's codecs, stream condition and device decoder. No player can guarantee playback of every damaged, encrypted or unsupported video.

## Build

1. Upload `bitanime-v70-github-source.tar.xz` to the repository root on the `main` branch.
2. GitHub Actions verifies the archive SHA-256 and applies the v70 package's own `scripts/patch_android.py`.
3. Open **Actions → Build BitAnime Pro v70.0 Android APK** and download `BitAnime-Pro-v70.0-APK` from Artifacts when the run succeeds.

The workflow creates a Debug-signed APK. The original release keystore and password material are intentionally excluded from the sanitized archive and must never be committed to this public repository.
