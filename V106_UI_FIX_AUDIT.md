# BitAnime Pro v106.0 — UI and Poster Fix Audit

## Source-level changes
- `getSeasonPosterUrl`: Season 1 custom/cache posters are no longer returned for missing Season 2+ posters; existing posters are also checked against earlier seasons.
- `renderWatchOrderNodes`: Dynamic text is escaped; each entry uses its own poster; duplicate or missing art gets a unique season-labelled placeholder and exact-season recovery.
- Season deck: Duplicate image URLs are replaced immediately by a season-specific placeholder while `fetchAllSeasonPostersBatch` repairs the underlying data.
- `detailWatchOrderBtn`: No longer hidden; it is visible on the Anime Details action rail.
- Poster CSS: Complete image is contained in the card rather than zoom-cropped; detail, catalog and Watch Order poster frames use a consistent 2:3 fit.
- Home workspace: Extra safe-area/dock clearance allows bottom rows to scroll above the floating navigation dock.
- GitHub Actions: Extracts from `/tmp/bitanime-source` (the same path used by `unzip`) instead of the stale v90 path.

## Scope and limits
The app requests the highest official CDN variant known from AniList/MAL/Kitsu. “4K” cannot be guaranteed for every title because poster providers do not necessarily publish 4K image files. This audit is static source validation; physical Android 15 UI verification is still required after installation.
