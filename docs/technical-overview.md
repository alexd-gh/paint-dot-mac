# Technical overview

How Paint.MAC works: how images are stored and drawn, where effects run, which file formats it reads and writes,
what it keeps on your Mac and how it's packaged. This describes behaviour, not source code, which isn't published.
To see each window, take the [screenshot tour](screenshots.md).

- [Architecture](#architecture)
- [Images, layers and tiles](#images-layers-and-tiles)
- [Drawing the canvas](#drawing-the-canvas)
- [History](#history)
- [Tools](#tools)
- [Adjustments and effects](#adjustments-and-effects)
- [Shader plugins](#shader-plugins)
- [Files and colour](#files-and-colour)
- [The .pmac format](#the-pmac-format)
- [Updates](#updates)
- [Data stored on your Mac](#data-stored-on-your-mac)
- [Packaging, signing and versions](#packaging-signing-and-versions)
- [Mapping to Paint.NET](#mapping-to-paintnet)

## Architecture

| Layer | What it is |
|---|---|
| Language and UI | Swift, AppKit for windows, panels and menus, SwiftUI for dialogs and Settings |
| Graphics | Metal for the canvas, the layer compositor and shader plugins |
| Dependencies | None outside macOS: Apple's frameworks only (AppKit, Metal, ImageIO, CoreText, ColorSync, Compression, Vision, Core Image) |
| Requirements | macOS 14 Sonoma or later; one universal binary for Apple silicon and Intel |
| Process model | One app process; no helpers, background agents or login items |
| Network | Only the update check: one HTTPS request to GitHub's API when you check, or once a day if you opted in |

The app is split into five parts: a **core** that holds documents, layers, history, selections, tools' pixel work and
the 61 adjustments and effects, with no user interface; a **renderer** that draws the canvas with Metal; **codecs**
that read and write files; an **on-device AI** part that wraps Apple's Vision and Core Image models; and the **app** itself, with the window, panels, Tool Bar, menus and dialogs.

## Images, layers and tiles

- **Layers are stored in tiles** of 256 × 256 pixels. Tiles that were never painted take no memory and read as
  transparent, so a large mostly empty layer is cheap.
- **Pixels are 8-bit RGBA with straight (unpremultiplied) alpha** in sRGB encoding, the same as Paint.NET's
  storage.
- **Tiles are shared until changed.** Duplicating a layer, taking a history snapshot or starting an effect shares
  tiles; the first change to a tile copies it. Each tile keeps a version number, so the renderer re-uploads only what
  changed.
- **Layer groups** are folders in the layer tree. They composite pass-through: a group's layers blend into what's
  below as if the folder weren't there, and the group's visibility and opacity apply to all of them.

## Drawing the canvas

- **Compositing on the GPU.** Each image keeps a composite of its visible layers on the GPU, computed in 32-bit
  floating point and updated per tile when a layer changes. All 14 blend modes run in one Metal kernel.
- **The same maths on the CPU.** A CPU compositor with the same blend formulas produces the flattened image that is
  saved, copied (Copy Flattened) and printed. Automated tests check that GPU and CPU agree.
- **Zoom.** The composite has a mip pyramid, so zooming out stays sharp and fast; zooming in shows nearest-neighbour
  pixels with an optional pixel grid. Two-finger scrolling pans and pinching zooms.
- **Colour.** The canvas is colour-matched from the image's profile to the display, so a Display P3 photo looks
  right on a P3 screen.
- **Memory.** Settings › Graphics sets the GPU cache per image (512 MB by default); when it's full, the least
  recently seen tiles are dropped and redrawn on demand.

## History

Every change is a history step: painting, selections, layer and image commands, adjustments and effects. A step
stores only the tiles it changed (shared with the current image until either changes), so history is unlimited and
stays small. The History panel jumps to any step; undoing and then making a change discards the redo steps, as in
Paint.NET. History lives in memory and isn't saved with the file.

## Tools

- **Brush strokes** are rendered into a coverage mask as you drag, then blended into the layer with the chosen blend
  mode, so a stroke never darkens where it overlaps itself. Pen pressure from a tablet, Sidecar or a Force Touch
  trackpad scales the brush width.
- **Selections** are masks with antialiased edges. The five combine modes (Replace, Union, Exclude, Intersect, Xor)
  apply to every selection tool, to Paste Selection and to the Magic Wand, whose flood fill compares colours within
  the tolerance on the layer or the whole image.
- **Shapes, lines and text** stay editable as vector objects with handles until you commit them, then become
  pixels on the layer. Text is laid out with CoreText.
- **Copy** puts the selected pixels on the clipboard as PNG and TIFF, cropped to the selection's bounds with
  transparency outside its shape. File › New reads the size of a clipboard image from its header without decoding
  it.

## Adjustments and effects

- **61 in all:** 13 adjustments and 48 effects, each a pure function of the source pixels and its settings.
- **Dialogs are generated** from each effect's declared controls (sliders, angles, check boxes, choices, colours,
  points), with Curves and Levels getting their own editors.
- **Live preview.** While a dialog is open the effect runs in the background, in parallel across CPU cores, and the
  canvas shows the result. Quick slider moves are coalesced and the newest settings always win. OK keeps the result
  as one history step; Cancel restores the layer.
- **Clean-room implementations.** The effects reproduce Paint.NET's behaviour and controls from its documentation,
  not its code, so results are close but not pixel-identical.

## AI Assist

- **On-device only.** Subject, people, face and text detection use Apple's Vision framework; Auto Enhance uses Core
  Image's automatic adjustments. The models ship with macOS, so nothing is downloaded, and no image leaves the Mac.
- **Soft selections.** Vision's masks become Paint.MAC's ordinary soft-edged selections, combined with the current one
  through the Tool Bar's selection mode, so every selection command and tool works on them afterwards.
- **What it analyses.** Selection commands look at the image as shown (all visible layers); Remove Background, New
  Layer from Subject and Pixelate Faces change only the active layer, as one undoable step.
- **Live Text** copies recognised text as plain text, or only the lines inside the selection.

## Shader plugins

- A plugin is a text file ending in `.pmeffect`: a Metal function `pm_effect` plus header comments that give its
  name, category and controls (`@slider`, `@angle`, `@checkbox`, `@choice`, `@color`).
- Plugins are compiled with Metal when they load and run on the GPU. They get the same generated dialog and live
  preview as the built-in effects.
- Paint.MAC watches `~/Library/Application Support/Paint.MAC/Effects`; adding, changing or removing a file updates
  Effects › Plugins without a restart. Compile errors are listed in Settings › Plugins.
- Plugins can only process pixels: Metal shaders have no access to files, the network or other apps.

## Files and colour

| Format | Read | Write | How |
|---|---|---|---|
| .pmac | ✓ | ✓ | Paint.MAC's own layered format ([below](#the-pmac-format)) |
| OpenRaster (.ora) | ✓ | ✓ | Zip with `stack.xml` and PNG layers; blend modes map to OpenRaster composite ops; groups are flattened into their layers' visibility and opacity |
| PNG, JPEG, HEIC, AVIF, TIFF, BMP, GIF, TGA | ✓ | ✓ | macOS ImageIO; saving flattens the image, and JPEG composites transparency over white |
| DDS | ✓ | ✓ | Written by Paint.MAC as uncompressed 32-bit BGRA |
| WebP, JPEG XL, camera RAW, others | ✓ | | Anything ImageIO decodes |
| Paint.NET .pdn | ✓ | | Paint.MAC's own reader for Paint.NET's serialized format: layers, names, visibility, opacity and blend modes; best effort |

- **Colour profiles.** An embedded RGB profile is kept with the image and saved back. Image › Color Profile can
  assign a profile (reinterpret the pixels) or convert to one (change the pixels to keep the look).
- **HDR.** HDR images (for example HDR HEIC or AVIF) are tone-mapped to standard range when opened, since layers are
  8-bit.

## The .pmac format

A `.pmac` file is a zip archive, documented so that other tools can read it:

| Entry | Contents |
|---|---|
| `manifest.json` | `{"format":"pmac","version":1,"width":W,"height":H,"layers":[…],"icc":"profile.icc"}`; layers are listed bottom to top, each with `name`, `visible`, `opacity` (0–1), `blendMode`, `file` and, for layers in groups, `groups` (outermost first, each with `id`, `name`, `isVisible`, `opacity`) |
| `layers/N.png` | Layer N's pixels: straight-alpha, sRGB-encoded 8-bit RGBA |
| `profile.icc` | The image's colour profile, when it has one |

Blend mode names are `normal`, `multiply`, `additive`, `colorBurn`, `colorDodge`, `reflect`, `glow`, `overlay`,
`difference`, `negation`, `lighten`, `darken`, `screen` and `xor`.

## Updates

- **One request:** `GET https://api.github.com/repos/alexd-gh/paint-dot-mac/releases/latest`, with a generic user
  agent and no account, cookies or identifier (an ephemeral session, nothing cached on disk by the system).
- **When:** whenever you choose Check for Updates (Paint.MAC menu, Settings › Updates, About), and, only if you
  ticked the box on the license prompt or turned it on in Settings, once a day: 20 seconds after launch and then
  hourly, each time only if the last check was a day or more ago.
- **Free repeat checks:** Paint.MAC keeps the answer and GitHub's ETag, so a repeat check gets "304 Not Modified",
  which doesn't count against GitHub's limit of 60 anonymous requests an hour per network.
- **Comparing versions:** release numbers compare part by part as numbers (0.10 is newer than 0.9). Only releases
  on github.com with a numeric tag are accepted.
- **How it updates:** a copy in `/Applications` (or `~/Applications`) with Homebrew's `Caskroom/paintdotmac`
  folder is a Homebrew install: **Update in Terminal** writes a small `.command` script to the temporary folder and
  opens it in Terminal, which runs `brew upgrade --cask alexd-gh/tap/paintdotmac`; Homebrew quits Paint.MAC,
  replaces it and reopens it. Any other copy gets **Download**, which opens the release page. Paint.MAC never
  downloads or installs anything itself.

## Data stored on your Mac

| Location | Contents |
|---|---|
| `~/Library/Preferences/com.region03.paintdotmac.plist` | Settings (panel fading, delete keys, canvas shadow and checkerboard, GPU cache), panel positions and visibility, rulers, pixel grid and units, the last New Image size, the Colors panel's More state, license acceptance, update choices (automatic checks, last check, skipped version) and the last release seen with its ETag |
| `~/Library/Application Support/Paint.MAC/Effects/` | Your shader plugins |
| `~/Library/Saved Application State/com.region03.paintdotmac.savedState` | Window state kept by macOS |

Nothing else is written outside the files you save, apart from the temporary script **Update in Terminal** hands to Terminal. Settings from development builds under the old identifier
(`dev.paintmac.PaintMAC`) are copied over once on first launch.

## Packaging, signing and versions

- **Universal app** for Apple silicon and Intel, signed with a Developer ID, built with the hardened runtime and
  notarized by Apple; the notarization ticket is stapled, so it opens offline.
- **Versions** are `major.minor`; the **build number** is the number of commits in the build, so it only goes up.
  About shows both, the commit and the build date, and lists the changes since the previous release.
- **Light and dark app icon.** On macOS 26 and later the Dock and Finder switch it with the system appearance;
  About shows the matching one.
- **Releases** are published on this repository's Releases page with their notes, and the Homebrew cask
  `paintdotmac` in [alexd-gh/homebrew-tap](https://github.com/alexd-gh/homebrew-tap) points to them.

## Mapping to Paint.NET

| Paint.NET 5.2 | Paint.MAC |
|---|---|
| Image tabs (thumbnails at top right) | Same, in the window's toolbar |
| Tools, History, Layers, Colors windows (F5–F8) | Same floating panels and keys, also ⌘1–⌘4 |
| Toolbar with tool options | The Tool Bar under the title |
| Ctrl shortcuts | ⌘ shortcuts (Ctrl+Y redo is ⌘Y) |
| Colors window "More >>" | **More »** on the Colors panel |
| Layer Properties (F4), 14 blend modes, opacity 0–255 | Same |
| Layer folders (6.0) | Layer groups |
| Adjustments (13), Effects (48 in 9 submenus) | Same menus and names |
| CodeLab plugins (.NET) | ShaderLab and `.pmeffect` GPU plugins; .NET plugins can't run on a Mac |
| .pdn | Opens .pdn; saves layers as .pmac or OpenRaster |
| Settings › UI, Tools, Graphics, Diagnostics | Settings › Interface, Canvas, Tools, Pen & Tablet, Graphics, Color, Plugins, Diagnostics |
