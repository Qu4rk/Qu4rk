# Profile artwork

The current README uses one image: `qu4rk-ascii.gif`, an animated bright-purple ASCII wordmark spelling `QU4RK` on a dark terminal background. The GIF cycles through ten 4-second decode styles in a shuffled order: burst, rain, implode, wipe left-to-right, cascade down, diagonal bottom-left, wipe right-to-left, scatter, diagonal top-left, and cascade up. Each pass wipes the bright wordmark to dim ghost characters, then scrambles them back into place. The animation is 960 × 280, 1000 frames at 25 FPS, 40 seconds, looping seamlessly. Its static fallback is `qu4rk-ascii.svg`.

The profile copy lives in `README.md` and links directly to each project. The previous QuarkMade artwork and nameplate remain in this folder for reference and rollback, but the current README does not reference them.

The older `nameplate-chillax-medium.svg`, `hero.svg`, `hero.webp`, `signoff.svg`, `cachesnipe.svg`, `source/`, and `assets/*.svg` files come from earlier QuarkMade-themed profile designs. Their tokens were: background `#0B0A12`, white `#FFFFFF`, primary violet `#4442DB`, gold `#D4AF37`, lavender `#A594F9`; display lettering used Chillax Medium and Satoshi Regular. Run `npm install` and `npm run build:assets` from the repository root to regenerate the legacy assets. They are retained as source material, not used by the current README.

## Screenshot sources

- `talli.webp`: cropped from the public Talli repository's `assets/readme/dashboard.png`, an actual application screenshot with fictional demo names and scores. [Original](https://github.com/Qu4rk/Talli/blob/main/assets/readme/dashboard.png).
- `chronotomi.webp`: actual homepage screenshot captured from https://www.chronotomi.com/ on 6 November 2026 at a 1440 × 1000 viewport, encoded as WebP.
- `lumina.webp`: actual Lumina Living website screenshot captured on 27 September 2026.
