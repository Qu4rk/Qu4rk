# Profile artwork

## Current profile

The README uses two local assets:

- `qu4rk-hero.svg`: a hand-authored 1200 × 440 editorial header. Warm paper `#F2ECDF`, ink `#141310`, muted text `#5C574D`, and one burnt-orange accent `#B84020`. Georgia is used for the display name, system sans for descriptions, and monospace for labels. It contains no scripts, remote fonts, or remote images.
- `qu4rk-workboard.webp`: a 1200 × 344 triptych built from the existing Talli, Chronotomi Wealth, and Lumina Living screenshots. The source screenshots below are kept so the board can be rebuilt or replaced.

The profile copy lives in `README.md` and links directly to each project. The previous QuarkMade artwork and nameplate remain in this folder for reference and rollback, but the current README does not reference them.

## Sources

- `talli.webp`: cropped from the public Talli repository's `assets/readme/dashboard.png`, an actual application screenshot with fictional demo names and scores. [Original](https://github.com/Qu4rk/Talli/blob/main/assets/readme/dashboard.png).
- `chronotomi.webp`: actual homepage screenshot captured from https://www.chronotomi.com/ on 6 November 2026 at a 1440 × 1000 viewport, encoded as WebP.
- `lumina.webp`: actual Lumina Living website screenshot captured on 27 September 2026.

## Legacy QuarkMade artwork

The older `nameplate-chillax-medium.svg`, `hero.svg`, `hero.webp`, `signoff.svg`, `cachesnipe.svg`, `source/`, and `assets/*.svg` files come from the earlier QuarkMade-themed profile. Their tokens were: background `#0B0A12`, white `#FFFFFF`, primary violet `#4442DB`, gold `#D4AF37`, lavender `#A594F9`; display lettering used Chillax Medium and Satoshi Regular. Run `npm install` and `npm run build:assets` from the repository root to regenerate the legacy assets. They are retained as source material, not used by the current layout.
