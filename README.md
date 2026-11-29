# BitAnime Pro v66.0

This repository builds the supplied BitAnime Pro v66.0 Android application.

## Build

1. Upload `bitanime-v66-source.tar.gz` to the repository root on the `main` branch.
2. GitHub Actions verifies the archive SHA-256 and builds the Android Debug APK.
3. Open **Actions → Build BitAnime Pro v66.0 Android APK → Artifacts** and download `BitAnime-Pro-v66.0-APK`.

The source archive used for this build is sanitized: it contains the v66.0 app source, Capacitor configuration, Android compatibility patch script and app assets. It does **not** contain the private release keystore. The workflow therefore produces a Debug-signed APK.

Archive SHA-256:

`cba47f28d32115ae53b94e4e9bd8cf231ab9489c1770775caefaa043ec8c3014`
