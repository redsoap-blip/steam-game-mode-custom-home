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
- **Main/QAM Panel Transparency** (checkbox, default `No`) — `Yes` applies a semi-transparent `rgba(14,20,27,0.62)` surface to the Main Menu, in-game navigation/App columns and QAM; `No` keeps the native panel background. Panel surface opacity only, no backdrop blur.
- **Main/QAM Dim** and **Main/QAM Blur** (checkboxes, both default `Yes`) — independently toggle the dim (`rgba(0,0,0,0.7)`) and blur (`blur(8px)`) of the main-window backdrop layer when opening the Main Menu or Quick Access Menu (both menus are affected at once, pure CSS). Setting `Main/QAM Dim` to `No` removes dim while keeping blur, setting `Main/QAM Blur` to `No` removes blur while keeping dim, and setting both to `No` removes both. These two toggles only cover that CSS backdrop layer; the system-level blur behind the panels (gamescope blur) is controlled by `Main/QAM Panel Blur`.
- **Main/QAM Panel Blur** (checkbox, default `Yes`) — controls gamescope compositor blur behind the panels. With `Yes`, blur is kept on whenever the Main Menu or QAM is open (the toggle supplies it for QAM), and it is turned off again when both are closed. With `No`, blur is turned off immediately and native requests are intercepted so reopening the Main Menu cannot turn it back on. Blur is shared globally and shows through both Main and QAM; **it is only visible when a game is running and provides a game image to blur, not on the Big Picture home itself**. The `panel-blur-hook.mjs` file is shipped with the theme: run it from the enabled theme folder on the target device (`node panel-blur-hook.mjs`). It injects once and exits with no background polling; run it again after Steam restarts or the SP page reloads. The hook detects menu changes by wrapping `MenuStore`'s `OpenSideMenu` / `CloseSideMenus`, and toggle changes by observing CSS Loader style insertions/removals. The `Yes` / `No` values each inject marker-only CSS (`:root { --tvdeck-panel-blur: 1 }` / `0`, no visual change); if it is unavailable the hook does not interfere.

Rounded corners also cover the friend avatars in Quick Access, the game details friend section and activity feed, the friend hover popup, the `+N` remainder tile, achievement and review icons, the game info box art, the context menu and more; everything follows the `Rounded Corners` toggle and `Corner Size` slider.

## Install

Copy the `tvdeck Home Bundle` folder into `~/homebrew/themes/` and enable it in CSS Loader.

## Note

Enabling this theme hides the home tabbed content area below the docked Recent Games row — the "Recently Updated" shelves and anything else that normally sits under Recent Games are removed entirely, so they cannot show through or overlap the cards. Turn the theme off to get them back.

## Known limitation

It relies on Steam class names that a client update can rename; the docked row and label placement can also drift on unusual resolutions.
