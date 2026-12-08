# Visual design

Proposed on 5 December 2026 and applied on 8 December 2026 (app #29 theme, app #30 format picker): give the app a dark, electric blue/violet look that evokes Magic, and replace the format list control with a picker made of card-art tiles. This document owns the visual direction, colour and surface tokens, the reference material and the format-art policy. The mobile UI/UX standards (thumb-zone actions, four type sizes and two weights, 4/8-point grid, 60/30/10 colour use, AA contrast, 48 dp targets) stay in the app README and still apply. The format catalogue and its picker behaviour belong to [Formats](./formats.md).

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

The app implements these in `src/theme/tokens.ts` (dark only; `useColors()` keeps the API for a later light set) and a unit test checks every text/surface pair for AA and outlines for 3:1.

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
| `accent.violet` | `#8B5CF6` | Glow colour only; on cards it is 4.2:1, so accent text and icons use `#A78BFA` (≥ 5.8:1 on every surface) |
| `accent.violet.solid` | `#7C3AED` | Primary buttons, selected chip/tab fill; white label ≈ 5.7:1 |
| `accent.blue` | `#4F7BFF` (text use `#7C9CFF`, ≥ 6:1) | Secondary accent, links, progress |
| `accent.gradient` | `#7C3AED` → `#4A5BE0` (135°) | Primary action only; the blue end is darkened from `#4F7BFF` (3.7:1 with a white label) to keep 5.4:1 |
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

1. **Search and families.** A search field at the top (aliases such as EDH and cEDH work as today), then a horizontal row of family chips: Constructed, Commander, Limited, Cube, Multiplayer, Community, Device play, Custom. The selected chip uses `accent.violet.solid`.
2. **Art tiles.** Below, a two-column grid of tiles (one column with large text sizes). Each tile shows the cropped Magic artwork as a strip on top, fading into the card, then on the card surface the format name, a short hint (for example "100 cards · multiplayer") and the artist credit in small text, up to two lines each. The first family chip, **Popular**, lists the most played formats in a fixed order; the other chips list their whole family. (A first version laid the text over the art under a dark scrim; on a 320 dp screen the scrim hid most of the art and cut the hint and credit, so the text moved below the art.)
3. **Selection.** Tapping a tile selects it directly (no extra "Continue" step) and the banner below replaces the grid; every catalogue entry has one profile today, so no variant sheet is needed. A search shows matches from every family.
4. **Selected summary.** After selection the form shows a banner with the same art, a check icon, the format and profile name, the full credit (artist, card, set) and "Change format".
5. **Custom.** Custom and host-declared formats use an abstract violet/blue gradient tile with an icon instead of card art.

Accessibility:

- Each tile is one radio option with a screen-reader name of format name plus hint ("Commander, 100 cards, usually 4 players"); the artwork is decorative and hidden from screen readers; the artist credit is read only in the detail sheet.
- Tile text never sits on the artwork, so its contrast is the normal text/surface pair (checked by the token contrast test) whatever the image.
- Selection is shown by the check badge and the "Selected" state, not by glow alone. Tiles meet the 48 dp minimum and keep the name readable at the largest text size (tiles switch to one column).

## Card art sourcing

The tiles use real Magic artwork, which is Wizards of the Coast intellectual property. The app may show it under the [Wizards Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy), which requires the app to stay free to use (no paywall or paid unlock of the artwork) and to show this notice in the About/legal screen:

> Magic Session Planner is unofficial Fan Content permitted under the Fan Content Policy. Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.

Rules for the images:

- **Curated, not live.** Each catalogue format has one chosen artwork: the card name and set, the [Scryfall](https://scryfall.com/docs/api/images) card id, the artist name and the `art_crop` image. Choose recognisable, iconic art per format (for example a well-known legendary creature for Commander, a classic common for Pauper). Because the images are bundled in the app, the selection lives in the app repository (`scripts/format-art/curation.json`, credits in `credits.json`), keyed by catalogue code; a new catalogue format without an entry shows the gradient tile until art is curated.
- **Bundled, not fetched at runtime.** A build script downloads the chosen `art_crop` images once, resizes them to one tile size (WebP, 600 × 440; the tiles scale it down) and bundles them in the app (`npm run format-art`). The app makes no requests to Scryfall or Wizards while running: this keeps the no-arbitrary-fetch rule, the offline picker and the privacy of users' IP addresses, and respects Scryfall's rate limits. The script sends a descriptive `User-Agent` and `Accept` header as Scryfall requires.
- **Credit the artist.** Every tile shows "Art: <artist>" and the detail sheet adds the card name and set. Do not crop out or alter the artwork beyond the provided `art_crop`, and do not add the images to marketing material without checking the policy again.
- **Budget.** 57 artworks (every catalogue format except `custom` and `digital-custom`) take about 3.1 MB. Entries without curated art use the Custom gradient tile.
- **Review.** Recheck the Fan Content Policy and Scryfall image guidelines during the weekly catalogue upkeep in [Formats](./formats.md#catalogue-lifecycle-and-rules-changes) and before any store publication. Payments or a paid tier would require removing the artwork or obtaining permission first.

## Applying the direction

Apply the tokens through the app's existing theme module so screens change by token rather than by hard-coded colours. Introduce the dark theme and the art-tile picker together in one app pull request, update the user guide screenshots (captured by the device E2E job) and keep the current UI/UX standards review as the gate. Report in that pull request the APK size difference.

Applied in app pull requests #29 (tokens on every screen), #30 (art-tile picker, About notice) and #31 (art strip above the text, picker screenshot for the guide). Bundled art: about 3.1 MB.
