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
- **Home Background Zoom** (slider, default `100%`) — 11 unlabeled steps from `50%` to `150%` in 10% steps (`100%` is the middle step). Scales the large home background artwork only (layout, mask and the image transition animation stay untouched); zooming in crops around the centre of the screen, zooming out exposes the background around the edges. Works independently of `Bright Background`.
- **Home Background Vertical Offset** (slider, default `0%`) — 11 unlabeled steps from `-25%` to `+25%` in 5% steps (`0%` is the middle step). Moves the large home background artwork up (negative) or down (positive) relative to screen height; use together with `Home Background Zoom` to avoid exposing empty edges at 100%.
- **Home Background Alignment** (slider, default `Native`) — `Native` → `Contain` → `Stretch`. Controls how the large home background artwork is fitted: `Native` leaves it untouched (Steam's native cover cropping), `Contain` shows the whole image (possible bars), `Stretch` fills without preserving aspect ratio.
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
- **Main/QAM Panel Transparency** (11-step unlabeled slider, default leftmost) — controls the Main Menu, in-game navigation/App columns and QAM panel surface like Steam's volume slider with no step text: the leftmost position keeps the opaque native panel background, and moving right increases transparency linearly from `rgba(14,20,27,0.962)` to `rgba(14,20,27,0.62)` (the former `Yes`). Panel surface opacity only, no backdrop blur.
- **Main/QAM Dim** and **Main/QAM Blur** (checkboxes, both default `Yes`) — independently toggle the dim (`rgba(0,0,0,0.7)`) and blur (`blur(8px)`) of the main-window backdrop layer when opening the Main Menu or Quick Access Menu (both menus are affected at once, pure CSS). Setting `Main/QAM Dim` to `No` removes dim while keeping blur, setting `Main/QAM Blur` to `No` removes blur while keeping dim, and setting both to `No` removes both. These two toggles only cover that CSS backdrop layer.

Rounded corners also cover the friend avatars in Quick Access, the game details friend section and activity feed, the friend hover popup, the `+N` remainder tile, achievement and review icons, the game info box art, the context menu and more; everything follows the `Rounded Corners` toggle and `Corner Size` slider.

## Install

Copy the `tvdeck Home Bundle` folder into `~/homebrew/themes/` and enable it in CSS Loader.

## Note

The theme hides the home tabbed content below the docked Recent Games row and removes its items from gamepad focus. To keep the card row as the bottom-most home layer and prevent Down from entering the hidden section, enable **Enable Nav Patch** in CSS Loader settings.

## Known limitation

It relies on Steam class names that a client update can rename; the docked row and label placement can also drift on unusual resolutions.
