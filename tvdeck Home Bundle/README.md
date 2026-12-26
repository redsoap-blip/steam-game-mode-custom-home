# tvdeck Home Bundle

Standalone CSS Loader theme that combines the four tvdeck-derived home screen themes plus tvdeck's global rounded corners into one entry:

- **tvdeck Focus Effect** — focus scaling, shadows and card parallax across Big Picture, the main menu, QAM and toasts, with a separate `Focus Sweep` toggle for the cover sheen.
- **Recent Games At Bottom** — docks the Recent Games card row with its name and playtime labels to the bottom of the home screen.
- **Titles Above Cards** — moves game titles above their tiles in the Recent Games row and hides the redundant heading.
- **Hide Friends Playing** — hides the friend avatars Steam draws on game tiles when friends are playing that game.
- **Transparent Play Bar** — tvdeck's transparent game detail play bar/section with the thick-glass sticky header.
- **Global Rounded Corners** — applies tvdeck's rounded-corner language across buttons, menus, panels, dialogs, the main menu, QAM, toasts, covers and more.

It also adds a bright home background option matching tvdeck's Top Shelf styling.

## Options

- **Bright Background** (default `Yes`) — shows the large home background artwork at full brightness with tvdeck's gradient mask and without the colour glow under the tiles; turn it off for Steam's default dimmed artwork.
- **Focus Effect** (slider, default `Apple TV (Parallax)`) — `Off` → `Subtle` → `Apple TV (Parallax)`. Controls scaling and parallax only.
- **Focus Sweep** (checkbox, default `Yes`) — toggles the cover focus sheen: `Yes` uses Steam's native diagonal sweep (no CSS override), `No` turns the sweep off without affecting scale, parallax or shadows.
- **Rounded Corners** (default `Yes`) — enables the global rounded corners. Turn it off for Steam's default sharp corners.
- **Corner Size** (slider, default `Standard`) — `Squarer` → `Standard` → `Rounder` corner radii.
- **Card Lift** (default `No`) — adds the lift styling to Home and Library covers: glass base, soft resting shadow, a larger/softer shadow and brightness boost on focus, with four-side bright outlines and Steam's native 2px focus outline removed. Rounded clipping (radius from `Corner Size`) and focus scaling/parallax always stay on; turning Card Lift off restores Steam's native border and focus outline. Replaces the separate Home Card Lift theme.
- **Hide friends playing** (default `Yes`) — hides the friend avatars Steam draws on game tiles when friends are playing that game.
- **Transparent Play Bar** (default `Yes`) — matches tvdeck's game detail page: fully transparent play bar/section and page root, with tvdeck's thick-glass sticky header when scrolled. Turn it off for Steam's default semi-transparent play bar strip.
- **Separate Play Button** (default `Yes`) — splits the Play button and its dropdown arrow into two independent buttons with a 12px gap; the arrow keeps its native 24×48 strip size with a `--tvrd-r-s` corner radius. Turn it off for Steam's joined pill.
- **Context Menu Style** (slider, default `tvdeck`) — `Native` → `Light` → `tvdeck` panel surface for context menus.
- **Context Menu Background** (slider, default `Blur`) — `No Scrim` → `Native` → `Blur` full-screen backdrop behind context menus.
- **Main/QAM Panel Style** (slider, default `Frosted`) — `Native` → `Frosted` surface for the Main Menu, in-game navigation/App columns and QAM.
- **Main/QAM Scrim** (slider, default `Native`) — `Native` → `No Blur` → `No Dim` → `Off` backdrop layer on the Steam main window when opening the Main Menu or Quick Access Menu (both are affected at once). `Native` keeps Steam's `rgba(0,0,0,0.7)` dim + `blur(8px)`; `No Blur` keeps the dim without blur; `No Dim` keeps the blur without the dim; `Off` hides the scrim entirely.

Rounded corners also cover the friend avatars in Quick Access, the game details friend section and activity feed, the friend hover popup, the `+N` remainder tile, achievement and review icons, the game info box art, the context menu and more; everything follows the `Rounded Corners` toggle and `Corner Size` slider.

## Install

Copy the `tvdeck Home Bundle` folder into `~/homebrew/themes/` and enable it in CSS Loader.

## Note

Enabling this theme hides the home tabbed content area below the docked Recent Games row — the "Recently Updated" shelves and anything else that normally sits under Recent Games are removed entirely, so they cannot show through or overlap the cards. Turn the theme off to get them back.

## Known limitation

It relies on Steam class names that a client update can rename; the docked row and label placement can also drift on unusual resolutions.
