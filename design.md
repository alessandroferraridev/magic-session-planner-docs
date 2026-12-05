# Visual design

Proposed on 5 December 2026: give the app a dark, electric blue/violet look that evokes Magic, and replace the format list control with a picker made of card-art tiles. This document owns the visual direction, colour and surface tokens, the reference material and the format-art policy. The mobile UI/UX standards (thumb-zone actions, four type sizes and two weights, 4/8-point grid, 60/30/10 colour use, AA contrast, 48 dp targets) stay in the app README and still apply. The format catalogue and its picker behaviour belong to [Formats](./formats.md).

## References

| Reference | What to take from it |
| --- | --- |
| ![Dark glass dashboard](./design/references/01-dark-glass-dashboard.png) | Near-black indigo background with a soft violet/blue light behind the hero area; rounded translucent cards with a thin light border; a two-tone headline where the second line is violet; circular option buttons where only the selected one glows; quiet secondary text and chevron rows |
| ![Violet glow components](./design/references/02-violet-glow-components.png) | Glass panels with a bright top edge; one solid electric-violet element per group (selected tab, active chip, primary action, toggle); a soft outer glow only on the active state; pill chips for filters; a floating bottom tab bar with a raised centre action |

These shots are mood references from third-party concept work, not assets to ship. Do not copy their layouts, icons or text into the app; use them to calibrate depth, glow and contrast.

## Direction

- **Dark first.** The default theme is a dark "night sky" surface. Keep a light theme only if the pilot asks for it; tokens below are named so a light set can be added later without renaming.
- **Arcane, not fantasy pastiche.** Magic is evoked by light (a violet-to-blue glow like a spell being cast), by the card art in the format picker and by the five colour-identity accents where they carry meaning. Avoid parchment textures, ornate borders and faux-medieval fonts on controls.
- **Glow means state.** Following 60/30/10, the glow and the solid violet are reserved for the selected item, the primary action and live status. Nothing decorative glows. Two glowing elements on one screen are the limit.
- **Glass with restraint.** Cards are translucent surfaces with a 1 dp light border and a subtle top highlight. On Android, real background blur is costly and inconsistent; use a solid translucent fill (no blur) there and keep blur for iOS only if it measures well.

## Colour tokens

Dark theme values. Contrast ratios are against `bg.base`.

| Token | Value | Use |
| --- | --- | --- |
| `bg.base` | `#0B0A1A` | App background (the 60%) |
| `bg.glow` | radial `#4C1D95` at 35% → transparent | One soft light behind the hero or the selected tile; never behind body text |
| `surface.card` | `rgba(255,255,255,0.06)` on `bg.base` (≈ `#17162A`) | Cards, sheets, tab bar (the 30%) |
| `surface.raised` | `rgba(255,255,255,0.10)` | Pressed state, nested controls |
| `border.subtle` | `rgba(255,255,255,0.10)` | Card and input outlines |
| `border.highlight` | `rgba(196,181,253,0.35)` | Top edge of a selected card or tile |
| `text.primary` | `#F4F2FF` | Titles and body (≈ 17:1) |
| `text.secondary` | `#A9A4C7` | Supporting text (≈ 8:1) |
| `accent.violet` | `#8B5CF6` | Accent text/icons, focus ring (≈ 4.6:1) |
| `accent.violet.solid` | `#7C3AED` | Primary buttons, selected chip/tab fill; white label ≈ 5.7:1 |
| `accent.blue` | `#4F7BFF` | Secondary accent, links, progress, the blue end of gradients |
| `accent.gradient` | `#7C3AED` → `#4F7BFF` (135°) | Primary action and the selected format tile border only |
| `glow.violet` | `#8B5CF6` at 45%, 16-24 dp blur | Outer glow of the single active element |
| `status.success` / `warning` / `danger` | `#34D399` / `#FBBF24` / `#F87171` | Status, always paired with text or an icon |

Colour-identity accents (white, blue, black, red, green) may tag Commander colour identity or a format's flavour in small pips. They never replace a text label and never colour whole surfaces.

Typography keeps the existing four sizes and two weights. A headline may use the two-tone treatment from the first reference (second line in `accent.violet`); body text stays in `text.primary`/`text.secondary`.

## Motion

- Selection animates a 150-200 ms glow fade and a 0.98 → 1.0 scale. A slower "spark" (a light sweep across the tile border) is allowed once, on confirming the format.
- Respect the OS reduced-motion setting: replace glow and sweep animations with an instant state change.
- No looping ambient animation on list or form screens; it costs battery and distracts from content.

## Format picker with card art

The format step becomes a visual picker instead of a list control. It still follows the searchable, progressive flow in [Formats](./formats.md#required-host-fields-and-player-experience).

1. **Search and families.** A search field at the top (aliases such as EDH, cEDH, Brawl work as today), then a horizontal row of family chips: Constructed, Commander, Limited, Cube, Multiplayer, Community, Device play, Custom. The selected chip uses `accent.violet.solid`.
2. **Art tiles.** Below, a two-column grid of tiles (one column with large text sizes). Each tile shows a cropped Magic artwork filling the tile, a dark gradient scrim on the lower half, the format name, a one-line hint (for example "100 cards · usually 4 players") and the artist credit in small text. Popular formats in the chosen family come first; the full family list follows.
3. **Selection.** Tapping a tile selects it: gradient border, `glow.violet`, a check badge in the corner. The bottom action becomes "Continue with Commander". Disambiguation (Brawl, Highlander, Commander 1v1) opens a small sheet of art tiles for the variants.
4. **Selected summary.** After selection the form shows a compact banner with the same art, the format name and "Change format", replacing the current icon card.
5. **Custom.** Custom and host-declared formats use an abstract violet/blue gradient tile with an icon instead of card art.

Accessibility:

- Each tile is one radio option with a screen-reader name of format name plus hint ("Commander, 100 cards, usually 4 players"); the artwork is decorative and hidden from screen readers; the artist credit is read only in the detail sheet.
- The scrim guarantees AA contrast for the tile text on every artwork; check the lightest crop of each image, not an average.
- Selection is shown by the check badge and the "Selected" state, not by glow alone. Tiles meet the 48 dp minimum and keep the name readable at the largest text size (tiles switch to one column).

## Card art sourcing

The tiles use real Magic artwork, which is Wizards of the Coast intellectual property. The app may show it under the [Wizards Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy), which requires the app to stay free to use (no paywall or paid unlock of the artwork) and to show this notice in the About/legal screen:

> Magic Session Planner is unofficial Fan Content permitted under the Fan Content Policy. Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.

Rules for the images:

- **Curated, not live.** Each catalogue entry stores one chosen artwork: the card name and set, the [Scryfall](https://scryfall.com/docs/api/images) card id, the artist name and the `art_crop` image. Choose recognisable, iconic art per format (for example a well-known legendary creature for Commander, a classic common for Pauper). The selection lives in the version-controlled catalogue data with the other format metadata.
- **Bundled, not fetched at runtime.** A build script downloads the chosen `art_crop` images once, resizes them to the tile sizes (WebP, about 600 × 440 and 300 × 220) and bundles them in the app. The app makes no requests to Scryfall or Wizards while running: this keeps the no-arbitrary-fetch rule, the offline picker and the privacy of users' IP addresses, and respects Scryfall's rate limits. The script sends a descriptive `User-Agent` and `Accept` header as Scryfall requires.
- **Credit the artist.** Every tile shows "Art: <artist>" and the detail sheet adds the card name and set. Do not crop out or alter the artwork beyond the provided `art_crop`, and do not add the images to marketing material without checking the policy again.
- **Budget.** About 80 catalogue entries at two sizes stay under roughly 4 MB in the APK. Entries without curated art fall back to the family's art, then to the Custom gradient tile.
- **Review.** Recheck the Fan Content Policy and Scryfall image guidelines during the weekly catalogue upkeep in [Formats](./formats.md#catalogue-lifecycle-and-rules-changes) and before any store publication. Payments or a paid tier would require removing the artwork or obtaining permission first.

## Applying the direction

Apply the tokens through the app's existing theme module so screens change by token rather than by hard-coded colours. Introduce the dark theme and the art-tile picker together in one app pull request, update the user guide screenshots (captured by the device E2E job) and keep the current UI/UX standards review as the gate. Report in that pull request the measured contrast of the tile scrim on the lightest artwork and the APK size difference.
