# tvdeck Home Bundle

Standalone CSS Loader theme that combines the four tvdeck-derived home screen themes into one entry:

- **tvdeck Focus Effect** — focus scaling, shadows, card parallax and gloss across Big Picture, the main menu, QAM and toasts.
- **Recent Games At Bottom** — docks the Recent Games card row with its name and playtime labels to the bottom of the home screen.
- **Titles Above Cards** — moves game titles above their tiles in the Recent Games row and hides the redundant heading.
- **Hide Friends Playing** — hides the friend avatars Steam draws on game tiles when friends are playing that game.

It also adds a bright home background option matching tvdeck's Top Shelf styling.

## Options

- **Bright Background** (default `Yes`) — shows the large home background artwork at full brightness with tvdeck's gradient mask and without the colour glow under the tiles; turn it off for Steam's default dimmed artwork.
- **Focus Effect** (default `Apple TV (Parallax)`) — choose `Apple TV (Parallax)`, `Subtle` or `Off`.

## Install

Copy the `tvdeck Home Bundle` folder into `~/homebrew/themes/` and enable it in CSS Loader.

## Note

Enabling this theme hides the home tabbed content area below the docked Recent Games row — the "Recently Updated" shelves and anything else that normally sits under Recent Games are removed entirely, so they cannot show through or overlap the cards. Turn the theme off to get them back.

## Known limitation

It relies on Steam class names that a client update can rename; the docked row and label placement can also drift on unusual resolutions.
