# Image_Fusionner

**Turn a background picture into a full set of 90×90 remote-control tiles — buttons, icons,
logos, text and borders included — and design it all in a visual editor in your browser.**

![The Image_Fusionner layout editor: a Samsung remote layout with the Info button selected and its icon settings open](docs/images/editor-overview.png)

Image_Fusionner is a PowerShell 7 + ImageMagick tool. You describe a remote-control skin,
app-launcher menu or tiled dashboard as a plain-text layout file (`r3c6 = !button = round_thick_coolwhite ; !icon = Info`),
and `script.ps1` slices the background into a grid of PNG tiles and draws every element onto
them. Since **v1.1.0** there's also a **layout editor**: a live preview of the grid where you
click a tile, pick pictures from thumbnails and nudge settings with − / + buttons, and it writes
the same text lines for you. **v1.2.0** adds the **canvas**: windows and elements drawn straight
onto the remote's page wallpaper. **v1.3.0** adds **special effects**, a per-layout **image quality**
setting, and tiles that always line up with the wallpaper.

[![Latest release](https://img.shields.io/badge/release-v1.3.0-c46a0a)](CHANGELOG.md)
&nbsp;Windows · PowerShell 7 · ImageMagick bundled · runs 100% on your PC

**Contents:** [What's new](#whats-new-in-130) · [Download & first run](#download--first-run) ·
[The layout editor](#the-layout-editor) · [Canvas & windows](#canvas--windows) · [How it works](#how-it-works) ·
[Requirements](#requirements) · [Folder structure](#folder-structure) ·
[Running the script](#running-the-script) ·
[Walkthrough](#walkthrough-from-layout-file-to-tile-set) · [Gallery](#gallery-the-rest-of-the-samples) ·
[Layout file reference](#layout-file-reference) · [Special effects](#special-effects) ·
[Configuration](#configuration-reference) · [Output & naming](#output-structure--file-naming) ·
[Caching](#caching-cleanup--preview) · [Troubleshooting](#troubleshooting) ·
[Sharing](#sharing-the-project-github-zip) · [Credits](#credits--licences)

---

## What's new in 1.3.0

- ✨ **Special effects** — one setting per layout (`!effect`): **Dim**, **Blur**, **Vignette**,
  **Noise / grain**, **Pixelate**, **Frosted glass**, plus the existing **Tilt-shift** and
  **Shadowbox**. This replaces the *Diorama effect* setting; `!diorama` lines still work. See
  [Special effects](#special-effects).
- 🎚️ **Image quality** — `!quality = standard | high | low` per layout, with a simulated preview in
  the editor. *Low* aims for the smallest files that still look good.
- 🎯 **Tiles always line up with the wallpaper** — the tile background is cut from exactly the
  part of the wallpaper the grid covers, on every grid size and for every layout.
- 📱 **Remote top bar** — *Whole remote screen* now also draws the top area of the real remote.
- 🖼️ **WebP pictures** — `.webp` files can be used for buttons, icons, images, logos and overlays
  (a `.png` with the same name wins); everything still renders to PNG.
- 🧹 The editor's effect list no longer has a "use script setting" entry; **None** is the default.

See the [changelog](CHANGELOG.md) and [docs/release-notes/v1.3.0.md](docs/release-notes/v1.3.0.md).

## What's new in 1.2.0

- 🪟 **Windows** — `!window` draws a rounded border with a **transparent** or **solid-colour**
  centre over the cells you choose, for sensor and select widgets.
- 🎯 **Draw on canvas** — a switch in every element's settings that paints the element onto the
  remote's page wallpaper instead of a tile, with X / Y nudges.
- 🖱️ **Drag to move** — drag the dashed box of the line you're editing to move it to other tiles.
- 📱 **Whole remote screen** view and a **Canvas wallpaper** setting in the editor.
- 🖼️ **PNG wallpapers** — backgrounds are written as PNG, transparency kept.
- 🗂️ **Works on every grid size** — 2×3, 4×6, 6×9 and 8×12.

See [Canvas & windows](#canvas--windows); the full list is in the [changelog](CHANGELOG.md) and
[docs/release-notes/v1.2.0.md](docs/release-notes/v1.2.0.md).

## What's new in 1.1.0

- 🖱️ **Visual layout editor** — live preview, click/drag tile selection, thumbnail pickers,
  hold-to-repeat − / + steppers, a font list from your PC, mouse-wheel zoom, undo/redo.
- 💾 **Can't lose work** — saves automatically, backs up every layout before overwriting it, and
  keeps unsaved edits in the browser if the editor stops.
- 🪟 **No console window** — `Start GUI.cmd` runs hidden and stops by itself when you close the tab.
- 📁 **Portable** — every copy of the folder runs its own editor on its own port and only touches
  its own files.
- 🎨 **Six themes** and a **Remote builder** button that jumps to the Remote Self-Control Builder.
- 📦 **One-click GitHub zip** with oversized backgrounds shrunk inside the zip.

The release notes are in [docs/release-notes/v1.1.0.md](docs/release-notes/v1.1.0.md).

---

## Download & first run

1. Download **`Image_Fusionner-v1.3.0.zip`** from the
   [Releases](../../releases) page (or **Code → Download ZIP**).
2. Right-click the zip → **Properties** → tick **Unblock** → **OK** (stops Windows from
   blocking the scripts), then **Extract All…** anywhere you like — Desktop, Documents, a USB stick.
3. Open the extracted folder and double-click **`Start GUI.cmd`**.
   The editor opens in your browser with the eight sample layouts ready to explore.
4. Pick a layout from the **Layout** drop-down, click a tile, change something — then press
   **Render tiles** to make the real PNGs in `Output_Images\`.

Nothing is installed: ImageMagick is bundled in `Bin\`, and everything stays inside the folder.
If Windows refuses to run the script, see
[If "Run with PowerShell" won't run the script](#if-run-with-powershell-wont-run-the-script).

---

## The layout editor

Double-click **`Start GUI.cmd`**. The editor opens in your web browser and runs entirely on your
PC — a small server (`gui.ps1`) reads `Source_Images\`, reads and writes the files in
`Grid_layout\`, and can run `script.ps1` for you. There's no window to keep open: it shuts itself
down a few seconds after you close the editor's browser tab. (To watch what it's doing, use
**`Start GUI (show window).cmd`** instead.)

### A live preview you can click

The middle of the page is the layout drawn over its background, the same way `script.ps1`
draws it — crop, buttons, icons, logos, text, borders, frames and the special effect. It's an
approximation; **Render tiles** makes the real output. Scroll the mouse wheel over it (or use
− / + above it) to zoom.

**Click a tile** to see every line that draws on it. **Drag**, or **Shift-click**, to select a
block; **Ctrl-click** adds single tiles. The selected tiles get an outline box (no tint over the
picture), and the line you're editing gets a dashed one — here a four-tile frame round the HDMI
buttons:

![Four tiles selected along the bottom row, with the frame line that covers them open in the inspector](docs/images/tile-selection.png)

To **move** a line, drag its dashed box onto other tiles (one undo step; the ghost turns red if it
would leave the grid).

The left column holds the layout's own settings — grid size, background, special effect, image quality — and
the **View** switches (tile grid, tile names, save automatically).

### Settings that start where they are

<img src="docs/images/element-settings.png" alt="The settings of a Text element: size, colour, font drop-down, anchor, offsets, bold, italic and underline" width="300" align="right">

Each line is a card in the inspector on the right, with one block per element (button, icon,
text…). Open **Settings** to change it:

- every value **starts from what's actually in use** — the line's own setting, or the default
  from `script.ps1` — never from zero;
- **−** / **+** step a number, and **holding** them keeps it changing (one undo step per hold);
- **reset** puts a setting back to its default; the count beside *Settings* shows how many are
  changed;
- **Font** is a drop-down of the fonts on your PC that ImageMagick can use.

Use **Add to the selected tiles** at the top to add a new line, **Add element** at the bottom
of a card to stack another element on the same tiles, and the ↑ ↓ arrows to change the drawing
order.
<br clear="right">

### Pick pictures, don't type them

Buttons, icons, logos, overlays, images and backgrounds are chosen from thumbnails of your own
`Source_Images\` folders, with a search box. Drop new files into `Source_Images\` and press
**Reload Source_Images** under **View** to see them.

![The picture picker showing the thick round and square buttons](docs/images/asset-picker.png)

### Render, check, repeat

**Render tiles** saves the layout and runs `script.ps1`. The panel under the preview (hidden
until you click one of its tabs) has:

- **Layout text** — the `.txt` file itself, editable; the preview follows as you type;
- **Render log** — the script's output as it runs;
- **Rendered tiles** — the preview sheets the script made, straight from `Output_Images\`;
- **Problems** — missing pictures, tiles outside the grid and unknown elements.

![The Rendered tiles tab showing the real preview sheet for the Jump-Menu layout](docs/images/rendered-tiles.png)

### Your files stay safe

- **Edits rewrite only the lines they touch.** Comments, blank lines and spacing in the `.txt`
  are kept, so hand-written and editor-written layouts mix freely.
- **Saved automatically** a moment after each change (switch it off under **View** and use
  **Save** / Ctrl+S instead).
- **Backed up** — before a layout is overwritten, the previous version is copied to
  `Bin\gui_backups\` (at most one per 10 minutes, 20 kept per layout).
- **Kept in the browser** — if the editor has stopped, a banner says so and your edits are held
  in the browser; they're saved as soon as `Start GUI.cmd` is running again.
- **Delete** sends a layout to the Recycle Bin, not into oblivion.
- **New layout** starts from a blank template (2×3, 4×6, 6×9 or 8×12) without the template's
  instruction notes, or **Duplicate** copies the one that's open. Names may use `&&` to share
  a file prefix (`Main&&rokuTV`), shown as *Main-rokuTV* in the list.

### Themes and the Remote builder

Pick a look from **Theme** in the header — **Automatic** (follows Windows), **Desktop**,
**Dark mode**, **Remote style**, **Midnight blue** and **High contrast**:

![The editor in the Desktop, Dark mode, Remote style and Midnight blue themes](docs/images/themes.png)

**Remote builder** opens the Remote Self-Control Builder on your remote
(`http://remote3-c92aa0.local:10123/` by default; change it under **View**) in a browser tab —
clicking it again goes back to that same tab instead of opening another.

### Keyboard

| Keys | Does |
|---|---|
| **Ctrl+S** | Save |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo |
| Arrow keys | Move between tiles |
| **Esc** | Clear the selection / close a picker |

---

## Canvas & windows

Tiles are 90×90 pictures, but the remote's **page** is bigger: it has a **wallpaper** behind the
tiles. The **canvas** is that wallpaper at the remote's screen size (480×854). Anything drawn on
the canvas sits *behind* the tiles, so it shows through transparent tiles — which is how you put
a frame around a sensor or select widget, or draw something that doesn't have to stop at a tile
edge.

![The editor's Whole remote screen view: two windows above a row of round buttons, with the window settings open on the right](docs/images/canvas-window.png)

Make the tiles transparent (`!background = transparent`), pick a wallpaper with
**Canvas wallpaper** (`!canvas = <background>`), then either:

- add a **window** — **Add line → Window (on canvas)**, or by hand:

  ```text
  r2c1, r2c2 = !window [style=Beveled 3D, color=#c0c0c0, thickness=6]
  r2c3, r2c4 = !window [center=#1e3a5f, opacity=70, color=white, thickness=5, roundness=14]
  ```

  The first leaves a see-through centre (the widget shows through); the second fills it with a
  colour at 70 % opacity. A window covers its cells exactly, so it lines up with a `!frame` on the
  tiles next to it. The window's *Settings* hold centre, opacity, border colour, thickness,
  roundness, style, gap from the cell edge and X / Y offset.

- or switch an element to the canvas — open its **Settings** and turn on **Draw on canvas**
  (`[canvas=yes]`). It's drawn exactly as it would be on its tile, on the wallpaper at the tile's
  place; **Canvas X** / **Canvas Y** (`canvasx`, `canvasy`) nudge it in pixels. Lines with an
  element on the canvas show a **Canvas** chip.

**Render tiles** saves the result next to your wallpapers, named like the tiles:
`Output_Images\Backgrounds\<layout>_canvas-<wallpaper>-<elements>.png`. Upload that PNG as the
page background on the remote.

![The rendered canvas: two windows and a round button on the wallpaper](docs/images/canvas-output.png)

Turn on **View → Whole remote screen** to see the page the way the remote shows it: canvas behind,
tiles on top. In the normal Tiles view the canvas is shown behind each tile.

**Good to know**

- A canvas element under an *opaque* tile is hidden by the tile, exactly as on the remote — use
  `!background = transparent` (or `!clear`) on tiles that should show the canvas through.
- The canvas follows the grid: cells are 480 ÷ columns pixels wide (2×3: 240, 4×6: 120, 6×9: 80,
  8×12: 60) and the grid starts 105 px from the top, as on a Remote 3. If your page is offset, a
  layout can override it with `!canvasgrid = left, top, cell, tile` (pixels, or `auto`).
- Wallpapers (including the plain ones from `Source_Images\Backgrounds`) are written as PNG, so
  transparency is kept; old `.jpg` wallpapers are recycled the first time you render.

---

## How it works

Think of it like a recipe, not a program: **`Source_Images\` is your pantry of ingredients** —
buttons, icons, logos, overlays, backgrounds. **`Grid_layout\` is the recipe card** — a plain-text
list of which ingredients go on which tile, and how. **`script.ps1` is the kitchen** that follows
the recipe and does the actual cooking. **`Output_Images\` is the finished plate.** Nothing about
that relationship is hidden behind code — the recipe card is a `.txt` file you can read top to
bottom, and the pantry is just a folder of PNGs. The editor is simply a nicer way to write the
recipe card.

### Why this approach

- **Runs straight from the folder.** There's no installer, no setup wizard, nothing to register —
  ImageMagick is already bundled in `Bin\`. Copy the folder anywhere and it works.
- **100% local.** No website, no account, no cloud render queue, no subscription. Everything runs
  on your machine, on your files, with no dependency on some service staying online.
- **Easy to fix later.** If something looks off after the fact — a logo's off-centre, a label's
  the wrong colour — you change one line and re-run. As long as `Source_Images\` and
  `Grid_layout\` still exist, the whole set can be rebuilt from scratch at any time.
- **Cheap to iterate.** The manifest cache means a small edit doesn't force a full re-render — only
  the background passes whose layout or assets actually changed get regenerated.
- **Ready for what's next.** If Unfolded Circle ever ships state-based icons (on/off, connected/
  disconnected, that sort of thing), you're basically already set up for it — that's just another
  `!icon` or `!overlay` line added to a tile that already exists in a recipe you already have.

The rest of this README is the guide to the script and the layout files: it walks through one
real layout end-to-end, shows the other samples as input/output pairs, then gives the full
syntax reference.

---

## Requirements

- **PowerShell 7** (`pwsh`). The script also runs under Windows PowerShell 5.1; the editor uses whichever is installed.
- **ImageMagick** — bundled at `Bin\magick.exe`, already configured. Nothing else needs
  installing; the script shells out to that executable directly.
- **Windows** — stale-output cleanup goes through the Recycle Bin API, so the tooling assumes
  Windows.
- **A web browser** (Edge, Chrome or Firefox) for the optional [layout editor](#the-layout-editor).
  It runs entirely on your own PC; nothing is uploaded anywhere.

---

## Folder structure

The script resolves its own location at runtime, so it can be launched from any working
directory as long as this layout stays intact:

```
Image_Fusionner\
    script.ps1                   <- the renderer: turns every layout into tiles
    README.md                    <- this file

    Start GUI.cmd                <- opens the layout editor in your browser (no window)
    Start GUI (show window).cmd  <- the same, keeping a console window open to watch it
    gui.ps1                      <- the editor's small local web server
    gui\                         <- the editor's page (index.html, app.js, style.css)

    Make GitHub zip.cmd          <- builds a clean zip of the project for sharing (see below)
    tools\make-package.ps1       <- what that button runs

    Bin\
        magick.exe               <- ImageMagick (+ its support files and licence)
        db\                      <- processing cache, created on first run
        gui_backups\             <- the editor's backup of each layout before it saves
        gui_cache\               <- preview-size copies of very large backgrounds

    Grid_layout\                 <- THE RECIPE CARDS — layouts that get PROCESSED, one run per .txt file
        Apps-Roku.txt
        Apps-Shield.txt
        Jump-Menu.txt
        Main&&rokuTV.txt
        Main&&shieldAV.txt
        Main&&shieldTV.txt
        Marantz.txt
        Samsung.txt

    Layout Templates\            <- BLANK starter files, one per grid size — NOT processed
        layout_2x3.txt              here; copy one into Grid_layout\ to start a new layout
        layout_4x6.txt
        layout_6x9.txt
        layout_8x12.txt

    Source_Images\                <- THE INGREDIENTS
        Backgrounds\              <- images to be cropped and tiled
        Buttons\                  <- *.png, referenced with !button
        Icons\                    <- *.png, referenced with !icon
        Logos\                    <- *.png, referenced with !logo
        Overlays\                 <- *.png, referenced with !overlay
        Images\                   <- *.png, referenced with !image (spanning art & banners)

    Output_Images\                <- THE FINISHED PLATE: generated tiles + preview sheets, auto-created
        Backgrounds\            <- the remote wallpapers (PNG) and canvas images

    VERSION                      <- the release number shown in the editor
    CHANGELOG.md                 <- what changed in each release
    docs\examples\                <- preview sheets used by this README
    docs\images\                  <- editor screenshots used by this README
    docs\release-notes\           <- release notes for GitHub releases
```

**Only `Grid_layout\*.txt` gets rendered.** `Layout Templates\` is a library of blank starters —
nothing there runs until it's copied into `Grid_layout\`. Any missing source folder is created
automatically on first run (with a warning in the log), so a bare checkout with just `script.ps1`
and `Bin\magick.exe` still works.

> Folder names are plural (`Logos`, `Overlays`, `Images`); the layout keywords that read from
> them are singular (`!logo`, `!overlay`, `!image`). There's no `Banners\` folder — banners are
> built with `!image` from `Images\` (`!banner` is kept as an alias of `!image` for older
> layouts).

Backgrounds can be `.png`, `.jpg`, `.jpeg`, `.bmp`, `.tif`, `.tiff`, or `.webp`. Whatever the
format, each one is cropped to the grid's aspect ratio and resized with Lanczos filtering before
it's sliced into tiles.

---

## Running the script

1. Drop one or more background images into `Source_Images\Backgrounds\`.
2. Add the PNGs you'll reference into the matching element folder (`Buttons`, `Icons`, `Logos`,
   `Overlays`, `Images`) — or just use what's already there; the project ships with a sizeable
   library of remote-control buttons, device/app logos, and glyph icons.
3. Either work from an example or start fresh:
   - To learn the syntax by example, open one of the eight layouts already sitting in
     `Grid_layout\` — the [walkthrough](#walkthrough-from-layout-file-to-tile-set) and
     [gallery](#gallery-the-rest-of-the-samples) below cover exactly what each one does.
   - To start clean, copy the matching blank from `Layout Templates\` into `Grid_layout\`,
     rename it, and write the tiles you want.
   - Or skip the typing: double-click **`Start GUI.cmd`** and use the
     [layout editor](#the-layout-editor) — **+ New layout** starts from a template for you.
4. Run it. Right-click **`script.ps1`** in File Explorer and choose **Run with PowerShell**:

   - **Windows 10** — it's right there in the normal right-click menu.
   - **Windows 11** — the default right-click menu is trimmed down; click **Show more options**
     at the bottom (or just hold **Shift** while right-clicking to jump straight to the full
     menu), and **Run with PowerShell** will be in that longer list.

   A console window opens, the log scrolls past, and the window closes itself when the run
   finishes.

5. Collect the results from `Output_Images\<LayoutName>\<Background>\`, plus a stitched preview
   image one folder level up — that stitched preview is exactly what the screenshots in this
   README show.

Every `.txt` sitting in `Grid_layout\` runs on each invocation — move or delete the ones you
don't want processed. The bundled samples each pin one specific background with
`!background = name`; the blank templates default to `!background = *all*` (every file in
`Backgrounds\`).

### If "Run with PowerShell" won't run the script

Windows's built-in **Run with PowerShell** command already works around the default execution
policy for that one run — so on most Windows 10/11 machines it just works, even though PowerShell
normally refuses to run unsigned scripts out of the box. Two things can still stop it:

- **The console flashes open and immediately closes with a "running scripts is disabled" (or
  similar) error.** This usually means the execution policy is locked down harder than default —
  common on a work/managed PC via Group Policy, less common on a personal machine. Open a regular
  PowerShell window (not as administrator) and run:

  ```powershell
  Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
  ```

  Confirm with `Y` when prompted. This only changes the policy for your own user account, and only
  requires local scripts to run unsigned (still fine for `script.ps1`) — it doesn't weaken
  anything system-wide. If it errors with something like *"overridden by a policy defined at a
  more specific scope"*, that machine's execution policy is locked by an administrator and you'll
  need to run the script from an unlocked machine, or ask whoever manages that PC to allow it. See
  Microsoft's own reference on execution policies for the full picture:
  [about Execution Policies](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies).

- **"Run with PowerShell" isn't in the context menu at all, even under "Show more options."**
  That's rarer, and usually means the `.ps1` file association got changed by something else.

---

## Walkthrough: from layout file to tile set

`Jump-Menu.txt` is the smallest of the bundled layouts, so it's the clearest way to see the whole
pipeline in one pass — a 4×6 grid (24 tiles) over the `Brass` background, run as-is with no
edits. Here's what it produces:

**Input** — `Grid_layout\Jump-Menu.txt` (trimmed to the real instruction lines):

```text
!grid = 4x6
!background = Brass

r1c1, r1c2, r1c3, r1c4 = !text = "Activity Menu" [font="English157-BT", size=55, bold=yes]

r2c1 = !button = square_thick_black, !logo = marantz-avr-remote [radius=15, size=65, y=12.5, x=12.5]
r2c2 = !button = square_thick_black, !logo = radio [radius=15, size=60, y=15, x=18]
r2c3 = !button = square_thick_black, !logo = vintage-vinyl-record-player-spinning-classic-black-lp [radius=15, size=65, y=12.5, x=12.5]
r2c4 = !button = square_thick_black, !logo = samsung-smart-tv [radius=15, size=65, y=12.5, x=12.5]

# ... rows 3-4 follow the same button+logo pattern ...

r5c1 = !button = square_thick_black, !logo = nvidia-shield-tv [radius=15, size=65, y=12.5, x=12.5]
r5c2, r5c3 = !border [thickness=2, roundness=10, color=grey]
r5c4 = !button = square_thick_black, !logo = the-roku-app [radius=15, size=65, y=12.5, x=12.5]

r6c1 = !button = square_thick_black, !logo = Windows App Mobile [radius=15, size=65, y=12.5, x=12.5]
r6c2 = !button = square_thick_black, !logo = jellyfin-mobile [radius=15, size=65, y=12.5, x=12.5]
r6c3 = !button = square_thick_black, !logo = Squeezelite [radius=15, size=60, y=15, x=15]
r6c4 = !button = square_thick_black, !logo = plex [radius=15, size=65, y=12.5, x=12.5]
```

**Output** — the stitched preview at `Output_Images\Jump-Menu\Jump-Menu_Brass.png`:

![Jump-Menu output: a gold brushed-metal background with "Activity Menu" in a script font across the top row, then a 4-wide grid of app/device logos on rounded black buttons, with a grey border box in row 5](docs/examples/jump-menu.png)

Line by line, that's:

- **`!grid = 4x6`** sets a 4-column, 6-row grid — 24 tiles total, each rendered at 90×90.
- **`!background = Brass`** tells the script to crop and resize `Source_Images\Backgrounds\Brass.jpg`
  to `360×540` (4×90 wide, 6×90 tall) before slicing it into tiles.
- **`r1c1, r1c2, r1c3, r1c4 = !text = "Activity Menu" [...]`** lists four tiles on one line with a
  single `!text` element — because it's `!text` on a multi-tile line, the title is drawn *once*
  across the full 360×90 strip in the custom font, then sliced back into four 90×90 tiles so it
  reads as one continuous headline. This produces a **merged** filename:
  `jump_menu_r1-1c1-4-brass-text_activity_menu-1.png` through `...-4.png` (one file per tile in
  the group, sharing the same artwork).
- **`r2c1 = !button = square_thick_black, !logo = marantz-avr-remote [...]`** is a plain single-tile
  instruction: the black square button from `Buttons\` is drawn first, then the Marantz logo from
  `Logos\` on top of it, shrunk to `65x65`, rounded to a `15`px radius, and nudged `12.5`px in
  from the top-left. Because button layers don't appear in filenames, this tile is saved as
  `jump_menu_r2c1-brass-logo_marantz_avr_remote.png`.
- **`r5c2, r5c3 = !border [...]`** greyscales those two tiles into a "window," then draws a grey
  frame stripe on the tiles that abut them (`r5c1`, `r5c4`, and the row above/below) — the flat
  grey box visible in row 5 of the screenshot. The window tiles themselves are saved as
  `jump_menu_r5c2-brass-border.png` and `jump_menu_r5c3-brass-border.png`.

Every tile not mentioned in the file — there are none left over in this particular layout, since
all 24 tiles are covered — would otherwise be written out as a plain 90×90 background crop with
no suffix at all, e.g. `jump_menu_r3c4-brass.png`.

---

## Gallery: the rest of the samples

Each of these ships ready to run in `Grid_layout\`. The snippets below are real excerpts, and the
images are the actual stitched previews the script produced from them.

### Apps-Roku.txt / Apps-Shield.txt — 4×6, an app-launcher grid

A `!image` banner across the top two tiles, a 4×4 grid of streaming-app logos on framed buttons,
a `!border` divider, and a labelled Return button:

```text
!grid = 4x6
!background = apps-background

r1c2, r1c3 = !image = roku banner
r2c1 = !button = square_button_framed_thin [size=90], !logo = xfin [roundness=15, size=70, y=12, x=12]
r2c2 = !button = square_button_framed_thin [size=90], !logo = vlc-media-player [roundness=15, size=70, y=12, x=12]
# ... 14 more logo tiles, rows 2-5 ...
r6c2, r6c3 = !border [roundness=5, thickness=2, color=white]
r6c4 = !button = round_thick_amber, !text = "Return" [size=14, bold=yes, color=black]
```

![Apps-Roku output: dark blurred background with a glowing purple "Roku TV" wordmark banner across the top, a 4x4 grid of streaming app logos on dark rounded buttons, and an amber circular Return button bottom-right](docs/examples/apps-roku.png)

### Samsung.txt — 6×9, a TV remote

A top `!image` logo banner, a framed `!image` d-pad spanning a 3×3 block, icon+text buttons
around it, `!border` and `!frame` groupings, and an HDMI-input row:

```text
!grid = 6x9
!background = black-textured

r1c1, r1c2, r1c3, r1c4, r1c5, r1c6 = !image = samsung-logo
r3c2 = !button = round_thick_black, !icon = Help [size=35, x=27.5, y=18], !text = "Help" [y=18, size=12]
r3c3, r3c4, r3c5, r4c3, r4c4, r4c5, r5c3, r5c4, r5c5 = !image = av_remote_dpad_framed_each
r7c3, r7c4, r7c5 = !border [thickness=2, roundness=5, color=blue]
r9c2, r9c3, r9c4, r9c5 = !frame [thickness=2, roundness=5, color=blue]
r9c2 = !button = square_thick_coolwhite, !icon = HDMI [size=35, x=27.5, y=18, color=black], !text = "HDMI 1" [y=18, size=12, color=black]
```

![Samsung output: dark textured background, blue oval Samsung logo banner across the top, a large circular d-pad with OK in the centre, Help/Info/Home/More/Picture/Sound/Menu/Back round and square buttons around it, and a blue-framed row of HDMI buttons at the bottom](docs/examples/samsung.png)

### Marantz.txt — 6×9, a dense AV-receiver remote

The busiest sample: hex-coloured `!border` windows, a `!frame` running the full right-hand
column, a d-pad `!image` across a 3×3 block, `!image` up/down pads across vertical tile pairs,
and roughly twenty labelled buttons:

```text
!grid = 6x9
!background = bru_alum

r1c2, r1c3, r1c4 = !border [color=#9d845b]
r1c6, r2c6, r3c6, r4c6, r5c6, r6c6, r7c6 = !frame [thickness=2, roundness=5, color=white]
r3c2, r3c3, r3c4, r4c2, r4c3, r4c4, r5c2, r5c3, r5c4 = !image = av_remote_dpad_backlit_coolwhite
r7c1, r8c1 = !image = updown_thick_black
r9c1, r9c2, r9c3, r9c4, r9c5, r9c6 = !image = marantz_banner
```

![Marantz output: brushed-metal background, a d-pad in the centre, Bright and ECO Mode coloured buttons above it, Info/Option/Back/Setup buttons around the sides, Trebble and Bass up/down controls at the bottom, a right-hand column framed in white listing FM/PS4/Roku/Shield/Xbox-One/Phono/Wii-U, and the Marantz wordmark banner across the very bottom](docs/examples/marantz.png)

### Main&&rokuTV / Main&&shieldAV / Main&&shieldTV — 6×9, remote "home" screens

Three device-specific home screens sharing one design: a `!frame` island across the whole top row
and another across the bottom two rows, a large spanning `!text` mode title, glass-plate
`!overlay` buttons, and a bottom banner. They demonstrate the
[`&&` filename trick](#the--filename-trick) — three `.txt` files, three output folders, one shared
`main_` file prefix:

```text
!grid = 6x9
!background = bru_alum2

r1c1, r1c2, r1c3, r1c4, r1c5, r1c6 = !frame [thickness=4, roundness=10, color=white]
r1c1 = !button = round_thick_black, !overlay = geometric_shape_glass_plate [size=80, x=5, y=5], !text = "Home<br>Assistant" [size=10, bold=yes]
r1c2, r1c3, r1c4, r1c5 = !text = "TV Mode" [size=65, bold=yes, italic=yes]
r1c6 = !button = round_thick_black, !overlay = geometric_shape_glass_plate [size=80, x=5, y=5], !text = "Samsung<br>Remote" [size=10, bold=yes]
r9c1, r9c2, r9c3, r9c4, r9c5, r9c6 = !image = roku banner
```

![Main-rokuTV output: brushed-metal background, a white-framed top strip with round Home Assistant and Samsung Remote glass buttons flanking a large italic "TV Mode" headline, a mostly empty middle, and a white-framed bottom strip with AVR Mode/Info/App Menu/Jump Menu buttons over a purple Roku TV banner](docs/examples/main-rokutv.png)

(`Main&&rokuTV.txt` -> output folder `Output_Images\Main-rokuTV\`, files prefixed `main_...`.)

---

## Layout file reference

A layout is a `.txt` file in `Grid_layout\`. It picks a grid size, chooses which background(s) to
run against, optionally sets a special effect and image quality, and then lists per-tile instructions.

- Blank lines are ignored.
- `#` starts a comment — everything after it on the line is dropped, whether the line is a whole
  comment or the comment trails real content.

### File-level directives

```text
!grid = 4x6                 # one of: 2x3, 4x6, 6x9, 8x12 (anything else falls back to 4x6)
!background = *all*         # process every image in Source_Images\Backgrounds
!background = sunset        # process only sunset.<ext> (matched without the extension)
!effect = Dim               # optional per-layout special effect — see Special effects (old name: !diorama)
!quality = standard         # optional image quality: standard | high | low
!canvas = sunset            # wallpaper the canvas (windows, [canvas=yes] elements) is drawn on
!canvasgrid = 0, 105, auto, auto   # optional: left, top, cell, tile in pixels — see Canvas & windows
```

`!grid` is `<columns>x<rows>`; all four supported grids share a 2:3 aspect ratio (`4x6` = 4 wide
× 6 tall = 24 tiles, `6x9` = 54 tiles, and so on). `!effect` (`none`, `Dim`, `Blur`, `Vignette`,
`Grain`, `Pixelate`, `Frosted glass`, `Tilt-shift`, `Shadowbox`; case-insensitive) overrides the
script's global `$SpecialEffect` for this layout only; leave it out to inherit the global setting.
`!diorama` is the old name and is still read.

`!quality` picks how the tiles (and this layout's canvas page) are encoded:

- **`standard`** — the default, unchanged.
- **`high`** — 32-bit colour, never a reduced palette, and a light sharpening pass on the
  background. Files are slightly bigger.
- **`low`** — dithered 128-colour palette on every tile and on the canvas page; much smaller files
  that look fine at normal size (dithering shows when zoomed in).

The shared wallpapers in `Output_Images\Backgrounds` are not affected by `!quality`.

### Tile instructions

A tile is named `r<row>c<col>`, one-based, row before column — `r1c1` is the top-left tile. One
instruction maps one or more comma-separated tiles to a comma-separated list of elements:

```text
r1c1 = !button = play, !icon = star, !text = "Watch Now"
```

**Elements are layered left → right = bottom → top.** In that example the button is drawn first,
the star icon on top of it, and the text on top of both.

Listing several tiles before the `=` applies the instruction to the whole group at once:

```text
r1c1, r1c2, r2c1, r2c2 = !logo = netflix
```

### Elements

| Element | Example | Reads from | Behaviour |
|---|---|---|---|
| `!button` | `!button = play` | `Buttons\` | Plain overlay: size, opacity, X/Y offset. |
| `!icon` | `!icon = star` | `Icons\` | Overlay with rounded corners, opacity, X/Y, and an optional flat recolour. |
| `!logo` | `!logo = netflix` | `Logos\` | Overlay with rounded corners, opacity, X/Y. |
| `!overlay` | `!overlay = glass` | `Overlays\` | Full-tile overlay (glass plate, frame graphic, etc.): size, opacity, X/Y. |
| `!image` | `!image = topbar` | `Images\` | Scales one picture across a **block** of tiles, then slices it back into 90×90 pieces. |
| `!text` | `!text = "Play"` | — | Font, size, colour, opacity, gravity, X/Y offset, plus faux bold/italic/underline. |
| `!border` | `!border` | — | Greyscales the listed "window" tiles and draws a frame on the tiles that abut them. |
| `!frame` | `!frame` | — | The inverse of `!border`: frames an "island" of tiles on its outward edges. |
| `!clear` | `!clear` | — | Makes the tile's background transparent (or faded, with an opacity override). |
| `!window` | `!window [center=transparent]` | — | A border with a transparent or coloured centre, drawn on the **canvas** (the page wallpaper) over the listed tiles. See [Canvas & windows](#canvas--windows). |

Asset names are given **without** the `.png` extension, and every asset must be a PNG.
`!boarder` is accepted as a spelling alias of `!border`; `!banner` as an alias of `!image`.

> `!button = *all*` isn't supported — name a specific button per tile.

Text supports manual line breaks with `<br>`, as seen in the gallery's `"Home<br>Assistant"` and
`"Multi<br>View"` labels above.

### Multi-tile behaviour

Listing more than one tile on an instruction behaves differently depending on the element — the
walkthrough above shows the `!text` and `!border` cases in practice:

- **`!logo` (and any other single-image element used as a general merge)** — the listed tiles are
  cut from the background as one region, resized down to a single 90×90 image, decorated, and
  that *same* finished image is copied into every tile slot in the group. Good for one big
  centred logo spanning several tiles while still producing the full tile count.
- **`!image`** — one picture is scaled across the whole block (fitted to keep its aspect ratio by
  default, or stretched to fill with `[aspect=no]`), then **sliced** back into individual 90×90
  tiles so the picture spreads across them. This is also how banners are made: list a full row
  and add `[aspect=no]` — see the Marantz and Roku banners in the gallery.
- **`!text`** — drawn once across the whole block at full resolution, then sliced into tiles, so
  the text spans them (the "Activity Menu" and "TV Mode" headlines above). Putting `!text` on a
  multi-tile line switches the *entire* line into this block/span mode — any other element on
  that same line is rendered once across the block too.
- **`!border` / `!frame`** — the frame is drawn per sub-cell so its stripe lines up correctly
  across the abutting edges of a merged block.

### Per-element overrides

Any element value can be followed by a `[ ... ]` block that overrides the script's global
defaults **for that element only** on that one line. Anything left out keeps its global value —
the gallery snippets above are full of these in practice (`[radius=15, size=65, y=12.5, x=12.5]`,
`[thickness=2, roundness=5, color=blue]`, and so on).

```text
!button = play    [size=50x50, x=20, y=20, opacity=85]
!icon   = star    [size=40x40, radius=8, opacity=90, color=white]
!logo   = netflix [size=70x70, x=10, y=10, radius=10]
!overlay = glass  [size=90x90, opacity=60]
!image  = topbar  [aspect=no, x=10, y=10, opacity=85]
!text   = "LIVE"  [font=DejaVu-Sans, size=16, color=yellow, gravity=South, bold=yes]
!border           [style=Raised, color=white, thickness=12, roundness=20]
!frame            [style=Raised, color=white, thickness=10, roundness=20, greyscale=yes]
!window           [center=#1e3a5f, opacity=70, color=white, thickness=5, roundness=14]
!button = play    [canvas=yes, canvasx=2, canvasy=-1]
```

Recognised keys (aliases in parentheses):

| Key | Applies to | Meaning |
|---|---|---|
| `size` (`s`) | button / icon / logo / overlay / image / text | ImageMagick geometry, e.g. `50x50` |
| `x` (`posx`) | all | horizontal offset in pixels from the gravity anchor |
| `y` (`posy`) | all | vertical offset in pixels from the gravity anchor |
| `opacity` (`op`, `o`) | button / icon / logo / overlay / image / clear | `0`–`100` |
| `radius` (`r`, `corner`) | icon / logo | rounded-corner radius in pixels |
| `color` (`colour`, `c`) | icon (recolour) / text / window border | colour name or `#RRGGBB` |
| `font` (`f`) | text | ImageMagick font name |
| `bold` (`b`) | text | `yes`/`no` — faux bold |
| `italic` (`i`, `italics`) | text | `yes`/`no` — faux italic (shear) |
| `underline` (`u`, `ul`) | text | `yes`/`no` — draw an underline rule |
| `gravity` (`g`) | text / image | ImageMagick gravity: `Center`, `North`, `South`, … |
| `aspect` (`ar`) | image | `yes` = fit within the block, `no` = stretch to fill |
| `style` (`st`) | border / frame / window | `Flat Solid` / `Beveled 3D` / `Raised` |
| `thickness` (`t`, `width`) | border / frame / window | stripe width in pixels |
| `roundness` (`round`) | border / frame / window | outer-corner radius in pixels |
| `greyscale` (`grey`, `gs`) | frame | `yes`/`no` — desaturate the tiles surrounding the island |
| `canvas` (`oncanvas`) | button / icon / logo / overlay / image / text | `yes` = draw on the canvas (page wallpaper) instead of the tile |
| `canvasx` (`cx`), `canvasy` (`cy`) | the same | nudge on the canvas, in canvas pixels |
| `center` (`centre`, `fill`) | window | `transparent` (a see-through hole) or a colour |
| `opacity` | window | opacity of a coloured centre, `0`–`100` |
| `inset` (`margin`, `pad`) | window | gap in pixels between the window and its cells' edge |

Yes/no keys accept `y/yes/on/true` and `n/no/off/false`.

> Don't use `rgb(r,g,b)` colours inside `[ ]` — the commas get read as key separators. Use a
> colour name (`white`) or hex (`#1a2b3c`) instead, as the gallery examples do (`#9d845b`,
> `color=blue`).

`!icon color` recolours the whole icon to a flat colour — the Samsung sample uses this to turn
white glyph icons black on light buttons (`!icon = MultiView [color=black]` on the iceblue
Multi View button is exactly that trick). `!text color` sets the text
colour. Bold, italic, and underline are **faux** styles drawn with ImageMagick primitives rather
than a real bold/italic font face, so they work with any font — see `"TV Mode"` above
(`bold=yes, italic=yes`).

---

## Special effects

A single switch — the script's global `$SpecialEffect`, or a per-layout `!effect` directive —
selects one optional treatment. None of the bundled samples turn this on, so it's off by default in
every screenshot above. (This was called *Diorama effects* before 1.3.0; `$DioramaMode` and
`!diorama` are still understood.)

**Whole-background effects** are applied to the background *before* it's split into tiles, so every
tile, merged region and image slice inherits them; buttons, icons, logos and text are composited
afterwards and stay crisp on top.

- **`none`** — no effect (the default).
- **`Dim`** — darkens the background (`$EffectDimAmount`, default 40 %), so icons and text stand out.
- **`Blur`** — Gaussian blur (`$EffectBlurSigma`, default 6).
- **`Vignette`** — darkens towards the edges (`$EffectVignetteStrength`, default 70 %).
- **`Grain`** — film-style noise (`$EffectGrainAmount`, default 25). It is random, so it differs on
  every render.
- **`Pixelate`** — big square pixels (`$EffectPixelSize`, default 6).
- **`Tilt-shift`** — a miniature/"tiny model" look: a sharp horizontal focus band with everything
  else blurred, plus a saturation and contrast boost.

**Window effects** act on `!border` windows:

- **`Frosted glass`** — the plain window tiles (no icon, logo, text, image or merge) show a
  blurred, lightened copy of the background instead of the greyscale cut-out (`$EffectFrostBlur`
  8, `$EffectFrostLighten` 15 %). Set `$EffectFrostGreyscale = "yes"` to keep them grey.
- **`Shadowbox`** — 3D recessed-window depth: the greyscale window tiles get an inner shadow along
  their outward-facing edges so the cut-out reads as sinking into a box. It has no visible effect on
  a layout that doesn't use `!border`, and it doesn't touch `!frame` islands.

Good to know:

- It's a single either/or switch; effects can't be layered.
- The effects change the **tiles' background only**. The canvas wallpaper
  (`Output_Images\Backgrounds`) is not changed, so a canvas drawn over the same picture stays sharp.
- The editor previews are approximations; **Render tiles** makes the real thing.

---

## Configuration reference

Every tunable lives in a clearly-commented block near the top of `script.ps1`; paths are resolved
automatically at runtime. Sizes are ImageMagick geometry strings, positions are pixel offsets
from a gravity anchor, and opacity is `0`–`100`. Current defaults:

- **Tile** — `90` px (the whole pipeline assumes square 90×90 output).
- **Button** — size `85x85`, offset `2.5`/`2.5`, opacity `100`.
- **Icon** — size `60x60`, offset `15`/`15`, opacity `100`, corner radius `4`, no recolour by
  default.
- **Logo** — size `60x60`, offset `15`/`15`, opacity `100`, corner radius `10`.
- **Overlay** — size `90x90`, offset `0`/`0`, opacity `100`.
- **Image** — keeps aspect ratio, auto-fits the block by default, offset `0`/`0`, opacity `100`,
  gravity `Center`.
- **Text** — font `DejaVu-Sans-Mono` (validated at startup, with an automatic fallback if it's
  missing), size `14`, colour `white`, offset `0`/`0`, opacity `100`, gravity `Center`;
  bold/italic/underline off by default.
- **Border** — style `Flat Solid`, colour `black`, thickness `3`, roundness `25`.
- **Frame** — style `Flat Solid`, colour `black`, thickness `5`, roundness `16`, surrounding
  tiles left in colour (`greyscale = no`).
- **Window** — style `Flat Solid`, border colour `white`, thickness `4`, roundness `16`, centre
  `transparent` (opacity `100` when coloured), inset `0`.
- **Canvas** — the remote screen is `480x854` px (`$RemoteBackgroundWidth` / `Height`); the grid starts
  at left `0`, top `105`; cell and tile size are `auto` (cell = 480 ÷ columns, tile = the whole cell).
- **Special effect** — `$SpecialEffect` is `none` by default; every effect has its own strength
  variable (`$EffectDimAmount` 40, `$EffectBlurSigma` 6, `$EffectVignetteStrength` 70,
  `$EffectGrainAmount` 25, `$EffectFrostBlur` 8, `$EffectFrostLighten` 15, `$EffectFrostGreyscale`
  no, `$EffectPixelSize` 6), and tilt-shift and shadowbox keep their own tuning variables.
- **Quality** — `standard` per layout unless `!quality` says otherwise.
- **Output encoding** — zlib compression level `9`, adaptive row filter, metadata stripped,
  reduced to a 64-colour PNG8 palette (biggest size win, can band smooth gradients — tiles with
  transparency automatically skip palette quantization to avoid alpha artifacts).
- **Cleanup / preview / cache** — stale output files are recycled (not deleted) after each run, a
  stitched preview sheet is rebuilt every run, and a manifest cache skips regenerating a
  background pass whose inputs haven't changed.

Open `script.ps1` itself for the full, individually-commented list — every setting above has its
own explanation right next to the variable. Every override in the gallery snippets above is a
per-line exception to one of these global defaults.

---

## Output structure & file naming

```
Output_Images\
    <LayoutName>\
        <LayoutName>_<Background>.png     <- stitched preview sheet (this is what's embedded above)
        <Background>\
            <tiles...>.png
```

Every `<Background>` folder always contains the **complete** tile set for the chosen grid (24
files for 4×6, 54 for 6×9, and so on) — tiles that weren't touched by any instruction are still
written out as plain background crops.

Filenames are prefixed with the layout name and encode the tile position, background, and any
decorating elements that landed on that tile:

```
<LayoutName>_r<row>c<col>-<background>[-icon_<x>][-logo_<y>][-image_<z>][-border][-frame][-text_<t>].png
```

Real example from the walkthrough above: `jump_menu_r2c1-brass-logo_marantz_avr_remote.png`.

Merged groups use the row/column span plus an index within the group instead of a single
`r<row>c<col>`:

```
<LayoutName>_r<R0>-<R1>c<C0>-<C1>-<background>[-tags]-<n>.png
```

Real example: `jump_menu_r1-1c1-4-brass-text_activity_menu-1.png`.

### Wallpapers and canvas images

```
Output_Images\Backgrounds\<Background>.png                             <- the remote wallpaper (480x854)
Output_Images\Backgrounds\<LayoutName>_canvas-<wallpaper>-<tags>.png   <- a layout's canvas image
```

The canvas image is named like the tiles: the layout (folder name with `&&` → `-`, lower-cased)
then `_canvas-`, the wallpaper and the elements drawn on it (`window`, `button_round_thick_black`, …).

### The `&&` filename trick

Putting `&&` in a **layout's filename** splits the output folder name from the per-file prefix.
The whole name (with each `&&` turned into a `-`) becomes the folder, but only the part **before**
the first `&&` becomes the filename prefix:

```
Main.txt           -> folder Main\           files main_r1c1-...
Main&&rokuTV.txt   -> folder Main-rokuTV\    files main_r1c1-...   ("rokuTV" is dropped from the prefix)
Main&&shieldAV.txt -> folder Main-shieldAV\  files main_r1c1-...
```

This is exactly how the three `Main&&...` samples in the gallery above stay in three separate
output folders (`Main-rokuTV`, `Main-shieldAV`, `Main-shieldTV`) while every file in all three
shares one `main_` prefix. (The layout editor lists these as `Main-rokuTV` and so on, matching
the output folders.)

---

## Caching, cleanup & preview

- **Manifest cache** (`Bin\db\`): each background pass records a signature covering the layout
  text, every source asset under `Source_Images\`, and the relevant config values. On the next
  run, a pass whose signature is unchanged *and* whose output files all still exist is skipped —
  this is the main speed-up on repeat runs. Any change under `Source_Images`, or to the layout or
  config, invalidates the cache automatically, so it never serves stale output.
- **Stale-file cleanup**: after writing a background's folder, any *other* file already sitting
  there (left over from a renamed element or removed asset) is sent to the Recycle Bin rather
  than permanently deleted, so it can be restored if needed.
- **Preview / contact sheet**: the tiles are stitched back into one full image at
  `Output_Images\<LayoutName>\<LayoutName>_<Background>.png` for quick inspection — this is the
  exact mechanism behind every screenshot in this README. It's rebuilt from whatever tiles are
  currently on disk, so it stays accurate even when the tile pass itself came from cache.

---

## Troubleshooting

- **"ImageMagick not found"** — check that `Bin\magick.exe` exists and hasn't been moved.
- **Font warning at startup** — the configured text font isn't installed; the script falls back
  to another available font automatically. Run `magick identify -list font` to see valid names.
- **"`!button = *all*` was removed"** — name a specific button per tile; the all-buttons wildcard
  isn't supported.
- **"Unknown element" warning** — a `!something` in a layout isn't a recognised keyword; check the
  spelling against the [Elements](#elements) table.
- **A background is skipped entirely** — a `!background = name` filter didn't match any file in
  `Backgrounds\` (matching ignores the extension), or the folder is empty.
- **A tile is skipped** — the instruction referenced a tile outside the chosen grid (e.g. `r5c1`
  on a `2x3` layout).
- **Colours inside `[ ]` misbehave** — `rgb(r,g,b)` was used; its commas get parsed as override
  separators. Use a colour name or hex code instead.
- **The editor doesn't open** — run **`Start GUI (show window).cmd`** to see its messages. If port
  8765 is taken by another program, run `pwsh -File gui.ps1 -Port 8790`. Without a window, its
  messages are also written to `Bin\gui_server.log`.
- **Several copies of Image_Fusionner** (say one unzipped in Downloads) — each copy runs its own
  editor on its own port (8765, 8766, ...) and only ever works on its own folder. The editor shows
  the full path of the layout file it's editing beside the layout list, so you can always see
  which copy you're in.
- **The editor says it has stopped** — it shuts down a few seconds after its last browser tab
  closes. Double-click `Start GUI.cmd` again; unsaved edits are kept in the browser and saved as
  soon as it's back.

---

## Sharing the project (GitHub zip)

Double-click **`Make GitHub zip.cmd`**. It builds `Image_Fusionner-v<version>.zip` (for this release
`Image_Fusionner-v1.3.0.zip`, named from the `VERSION` file) in the folder *above* the project, containing everything needed to run it and nothing that's generated:

- left out: `Output_Images\`, `Bin\db\`, `Bin\gui_backups\`, `Bin\gui_cache\`, the editor's logs,
  and any `.zip` files;
- backgrounds over 10 MB are resized (to 4096 px on the long side) inside the zip only, so every
  file fits GitHub's limits — your own copies aren't touched. Tiles are at most 720×1080 px, so
  nothing visible is lost.

The same rules are in `.gitignore`, so a repository made from this folder skips the same files.

`Bin\magick.exe` and friends are over GitHub's 25 MB limit for drag-and-drop uploads in the
web page. Push with **git** or **GitHub Desktop** (limit 100 MB per file), or attach the zip to a
**Release** (limit 2 GB) — which is how `Image_Fusionner-v1.3.0.zip` is published.

### Making a release

1. Put the new number in `VERSION` (e.g. `1.3.0`) and add a section to `CHANGELOG.md`.
2. Double-click **`Make GitHub zip.cmd`** → `Image_Fusionner-v1.3.0.zip`.
3. On GitHub: **Releases → Draft a new release**, tag `v1.3.0`, title *Image_Fusionner 1.3.0*,
   paste `docs/release-notes/v1.3.0.md` as the description, attach the zip, **Publish**.

---

## Credits & licences

- **ImageMagick** (`Bin\`) is © ImageMagick Studio LLC, distributed under the ImageMagick
  License — see `Bin\LICENSE.txt` and `Bin\NOTICE.txt`.
- **Logos** in `Source_Images\Logos\` and the brand banners in `Source_Images\Images\` are
  trademarks of their respective owners. They're included only so the sample layouts render, and
  this project isn't affiliated with or endorsed by any of them.
- **Background textures** in `Source_Images\Backgrounds\` come from their original creators and
  remain under those creators' terms.
