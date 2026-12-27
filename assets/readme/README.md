# Profile artwork

The current README uses three images. The header is `qu4rk-ascii-dark-flash.gif`, an animated bright-purple ASCII wordmark spelling `QU4RK` on a dark terminal background. The wordmark has a soft two-layer purple backglow and a light-to-deep purple row gradient. It holds bright, wipes to dim ghost letters, then a bright lavender beam flashes left to right across the dark lettering once, returning each character to dark behind it. After the flash, a left-to-right scramble wave settles the wordmark back to bright. The scramble sequence is deterministic; there is no scatter motion or shuffled variant. The animation is 960 × 280, 135 frames at 25 FPS, 5.4 seconds, looping seamlessly. Its static fallback is `qu4rk-ascii.svg`.

The two section-heading images are small ASCII animations: `ascii-projects-normal.gif` (580 × 128, cyan upright ANSI Shadow lettering, center-out wipe to ghost followed by row-by-row scramble decode) and `ascii-websites-normal.gif` (580 × 128, amber upright ANSI Shadow lettering, a shimmering glyph wave with a slight lift). Both loop seamlessly.

The profile copy lives in `README.md` and links directly to each project. The previous QuarkMade artwork and nameplate remain in this folder for reference and rollback, but the current README does not reference them.

The older `nameplate-chillax-medium.svg`, `hero.svg`, `hero.webp`, `signoff.svg`, `cachesnipe.svg`, `source/`, and `assets/*.svg` files come from earlier QuarkMade-themed profile designs. Their tokens were: background `#0B0A12`, white `#FFFFFF`, primary violet `#4442DB`, gold `#D4AF37`, lavender `#A594F9`; display lettering used Chillax Medium and Satoshi Regular. Run `npm install` and `npm run build:assets` from the repository root to regenerate the legacy assets. They are retained as source material, not used by the current README.

## Screenshot sources

- `talli.webp`: cropped from the public Talli repository's `assets/readme/dashboard.png`, an actual application screenshot with fictional demo names and scores. [Original](https://github.com/Qu4rk/Talli/blob/main/assets/readme/dashboard.png).
- `chronotomi.webp`: actual homepage screenshot captured from https://www.chronotomi.com/ on 6 November 2026 at a 1440 × 1000 viewport, encoded as WebP.
- `lumina.webp`: actual Lumina Living website screenshot captured on 27 September 2026.
