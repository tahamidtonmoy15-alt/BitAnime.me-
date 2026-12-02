# BitAnime Pro v106.0 (Build 106)

## UI and poster corrections
- Cleans up mobile title, synopsis and Watch Order typography.
- Restores a clear, right-aligned Watch Order action on the Anime Details screen.
- Prevents Season 2+ from falling back to Season 1's main poster.
- Detects duplicate poster URLs before rendering season cards and Watch Order rows.
- Attempts exact-season poster recovery using the entry's AniList/MAL identity.
- Uses an individually labelled fallback card when the provider has no distinct poster.
- Displays the complete portrait poster in its frame without forcing a zoom crop.
- Adds lower-page safe-area spacing so the fixed bottom dock does not cover content.

## Poster resolution note
The app requests the highest available image variant from supported providers. A genuine 4K poster cannot be guaranteed for every anime because the source providers do not publish every cover at 4K.

## Build and validation
- Application ID: com.bitanime.pro
- Version name: 106.0
- Version code: 106
- Java 17, Gradle 8.11.1, Android SDK 35
- Source-level HTML inline JavaScript syntax validation and GitHub Actions build validation required before release.
