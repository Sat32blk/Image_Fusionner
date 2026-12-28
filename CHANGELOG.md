# Changelog

All notable changes to Image_Fusionner. Version numbers follow [Semantic Versioning](https://semver.org/);
the current one is in the `VERSION` file.

## [1.3.0] — 2026-12-27

Special effects, image quality and exact wallpaper alignment. Existing layouts keep working.

### Added
- **Special effects** — `!effect = none | Dim | Blur | Vignette | Grain | Pixelate | Frosted glass |
  Tilt-shift | Shadowbox`, with a global `$SpecialEffect` and a strength setting per effect.
  Background effects are applied before the background is split into tiles; *Frosted glass* and
  *Shadowbox* act on `!border` windows.
- **Image quality** — `!quality = standard | high | low` per layout. *High* keeps full 32-bit colour
  and sharpens the background; *Low* uses a dithered 128-colour palette for much smaller files.
- **Editor:** *Special effect* and *Image quality* selects in *This layout*, both with a simulated
  preview; a *Remote top bar* view that draws the top area of the real remote in *Whole remote screen*.
- **WebP** pictures for buttons, icons, images, logos and overlays (a `.png` of the same name wins).
  Everything still renders to PNG.

### Changed
- The *Diorama effect* setting is now **Special effect** (`$SpecialEffect`, `!effect`). `$DioramaMode`
  and `!diorama` are still read.
- The editor's effect list no longer has a "use script setting" entry; **None** is the default.
- Tile backgrounds are cut from exactly the part of the wallpaper the grid covers, so they look
  slightly more zoomed in than before.

### Fixed
- Tiles not lining up with the canvas wallpaper, especially after changing the grid size.

## [1.2.0] — 2026-12-16

The canvas release. Layouts can now draw onto the remote's whole screen as well as onto tiles. The
layout file format is backwards compatible.

### Added
- **`!window`** — a rounded border with a transparent (cut-out) or solid-colour centre, for framing
  sensor and select widgets. Settings: `center`, `opacity`, `color`, `thickness`, `roundness`,
  `style`, `inset`, `x`, `y`. Drawn on the full cell box, so it matches a `!frame` on adjacent tiles.
- **Draw on canvas** (`canvas=yes`, alias `oncanvas`) for buttons, icons, logos, overlays, images
  and text, with `canvasx` / `canvasy` (aliases `cx` / `cy`) nudges in pixels.
- **`!canvas = <wallpaper>`** directive and **`!canvasgrid = left, top, cell, tile`** override.
- **Canvas output** in `Output_Images\Backgrounds` as `<layout>_canvas-<wallpaper>-<tags>.png`;
  stale ones are recycled.
- **Editor:** *Window (on canvas)* in the add-line list; *Draw on canvas* switch with Canvas X / Y in
  element settings and a *Canvas* chip on the line; Canvas wallpaper select; *Whole remote screen*
  view; the canvas shown behind the tiles in the Tiles view.
- **Drag to move** — drag the dashed box of the line being edited to move it to other tiles (one
  undo step; red ghost when off the grid).
- Rendered canvas images are listed under **Rendered tiles**.

### Changed
- Wallpapers / background images are written as **PNG** (PNG24, or PNG32 when transparent) instead
  of JPEG; old `.jpg` outputs are recycled.
- Canvas geometry follows the grid size: cell = 480 ÷ columns, grid top 105 px, tiles shown at the
  full cell size.
- Legacy `canvas:` lines are read as tile lines with every element on the canvas.

### Fixed
- Icons, images and buttons rendering in black and white with ImageMagick 7.1.2 (temporary PNGs are
  now forced to 32-bit colour).

### Notes
- Canvas placement was measured on a Remote 3 with a 4×6 page; other sizes use the same rule.

## [1.1.0] — 2026-11-02

The visual layout editor release. `script.ps1` and the layout file format are unchanged, so
every existing layout works as before.

### Added
- **Layout editor** (`Start GUI.cmd`, `gui.ps1`, `gui\`) — a local web page served by PowerShell:
  - live, approximate preview of the layout over its background (crop, buttons, icons, logos,
    overlays, images, text, borders, frames, tilt-shift and shadowbox);
  - click, drag, Shift- and Ctrl-click tile selection, shown as an outline box; the line being
    edited gets a dashed box;
  - inspector with one card per line and one block per element; add, delete and reorder lines
    and elements;
  - thumbnail pickers with search for buttons, icons, logos, overlays, images and backgrounds;
  - settings start from the value in effect; − / + steppers with hold-to-repeat; **reset** per
    setting; font drop-down of the fonts ImageMagick can use plus per-user font files;
  - mouse-wheel zoom; layout drop-down (`&&` names shown as `name-name`); undo / redo;
  - bottom panel (hidden until opened) with Layout text, Render log, Rendered tiles and Problems;
  - **Render tiles** runs `script.ps1` and streams its log;
  - New layout from a template (template notes stripped), Duplicate, Delete (to the Recycle Bin),
    open folder.
- **No lost work:** automatic saving (on by default), a backup before each overwrite, unsaved
  edits kept in the browser and offered back, and a banner when the editor has stopped.
- **Hidden launch and auto-stop:** `Start GUI.cmd` runs without a console window; the editor stops
  about 10 s after its last tab closes. `Start GUI (show window).cmd` keeps the console visible.
- **Portable copies:** every copy of the folder runs its own editor and only works on its own
  files; the full path of the open layout is shown beside the layout list.
- **Large backgrounds** (over 4 MB, or TIFF) get a preview-size copy so the editor stays quick.
- **Six themes:** Automatic, Desktop, Dark mode, Remote style, Midnight blue, High contrast.
- **Remote builder** button that opens the Remote Self-Control Builder in one reusable browser
  tab (the remote's address is set under **View**).
- **Version number** in the `VERSION` file, shown in the editor header.
- **`Make GitHub zip.cmd`** / `tools\make-package.ps1` — builds `Image_Fusionner-v<version>.zip`
  without generated files; backgrounds over 10 MB are resized to 4096 px (or stored as JPEG) inside
  the zip only.
- `.gitignore` and `.gitattributes` for a clean repository.
- README rewritten with editor screenshots; this changelog; release notes in `docs/release-notes/`.

### Notes
- The preview is an approximation of ImageMagick's output — use **Render tiles** for the real tiles.
- Windows only (Recycle Bin, hidden launch and folder opening use Windows APIs).

## [1.0.0]

- `script.ps1`: renders every layout in `Grid_layout\` into 90×90 tiles over each background,
  with buttons, icons, logos, overlays, spanning images, text, clear tiles, borders, frames,
  diorama effects, a manifest cache and stitched preview sheets.
- Blank templates for 2×3, 4×6, 6×9 and 8×12 grids and a library of sample assets.

[1.2.0]: ../../releases/tag/v1.2.0
[1.1.0]: ../../releases/tag/v1.1.0
