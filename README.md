# BitAnime v61.0

Android 15 Debug APK build workflow for the latest supplied BitAnime v61.0 source.

## One-time source upload

Upload the verified archive named **bitanime-v61-source.tar.gz** to the repository root (same level as this README). Do not upload the original ZIP containing the private signing keystore.

After the archive is pushed to `main`, GitHub Actions automatically builds the installable Debug APK. The APK is available under **Actions → Build BitAnime v61.0 Android APK → Artifacts**.

You can also start the workflow manually from the Actions tab after the source archive is present.
