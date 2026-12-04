# <img src="docs/images/icon.png" width="44" align="top" alt=""> Paint.MAC

**A native macOS raster image editor with Paint.NET's workflow.** One window for many images, floating Tools,
History, Layers and Colors panels, all 19 tools, unlimited undo, layers with 14 blend modes and layer groups,
13 adjustments and 48 effects with live preview, GPU shader plugins you can write in the app, and an AI Assist menu
that selects subjects and objects, removes backgrounds and objects, reads and translates text, and turns a plain
description into edits, on your Mac. Built for the Mac
with Swift, AppKit and Metal.

This repository holds Paint.MAC's release downloads, documentation and issue tracker. The app's source code is not
published. The Homebrew cask is in the shared tap [alexd-gh/homebrew-tap](https://github.com/alexd-gh/homebrew-tap).

![Paint.MAC: a layered image with the Tools, Colors, History and Layers panels](docs/images/main-window.jpg)

| | |
|---|---|
| Latest version | [0.9.2](https://github.com/alexd-gh/paint-dot-mac/releases/tag/v0.9.2) (December 3, 2026): photo metadata (EXIF, GPS, IPTC and XMP) is kept when you save, a new Image › Properties window shows it and can remove the location, and WebP and JPEG XL keep colour profiles ([what's new](CHANGELOG.md#092--2026-12-03)) |
| Requires | macOS 14 Sonoma or later |
| Runs on | Apple silicon and Intel (universal app) |
| Graphics | Metal (every Mac that runs macOS 14 has it) |
| Signing | Releases are signed with a Developer ID and notarized by Apple |
| Author | [lxndrdndkv](https://github.com/lxndrdndkv) |
| License | Freeware for personal, non-commercial use in the US; see [License](#license) |

[Install](#install) · [First launch](#first-launch) · [Features](#features) · [Keyboard shortcuts](#keyboard-shortcuts) ·
[Screenshots](#screenshots) · [Privacy](#privacy-and-files) · [Known limits](#known-limits) ·
[Screenshot tour](docs/screenshots.md) · [Technical overview](docs/technical-overview.md) · [.pmac format](docs/pmac-format.md) · [License](#license) ·
[Release history](CHANGELOG.md)

> Paint.MAC is not affiliated with, endorsed or sponsored by Paint.NET or dotPDN LLC.

## Install

```bash
brew install --cask alexd-gh/tap/paintdotmac
```

If Homebrew refuses to load a cask from an untrusted tap (Homebrew 7 and later), trust the tap first:

```bash
brew trust alexd-gh/tap
```

Without Homebrew, download `Paint.MAC-<version>.zip` from [Releases](https://github.com/alexd-gh/paint-dot-mac/releases),
unzip it and drag **Paint.MAC** to Applications.

| Task | Command |
|---|---|
| Update | `brew upgrade --cask paintdotmac` |
| Uninstall | `brew uninstall --cask paintdotmac` |
| Uninstall and delete settings and plugins | `brew uninstall --zap --cask paintdotmac` |

## First launch

1. **Opens like any app.** Releases are signed with a Developer ID and notarized by Apple, so macOS opens Paint.MAC
   without a warning.
2. **Accept the license.** The first launch shows the freeware license. Scroll to the end to turn on Accept;
   Quit closes Paint.MAC. You're asked again only if the license terms change. Tick **Check for updates
   automatically** there if you'd like a daily check for new versions (it's off unless you do; see
   [Updates](#updates)).

   <img src="docs/images/license-prompt.jpg" width="420" alt="The license prompt on first launch">
3. **A blank Full HD (1920 × 1080) image** opens with the four floating panels around it, as Paint.NET starts. Open pictures
   with File › Open (⌘O), by dropping them on the Dock icon, or from Finder's Open With menu. Settings › Canvas ›
   New images changes the size of new images, from presets up to 8K or a size of your own.
4. **Panels fade** when the pointer isn't over them, and snap to the canvas edges and to each other. Close one with
   its button or toggle it with F5–F8 (or ⌘1–⌘4); Window › Reset Window Positions puts them back in the corners.

## Features

### Workspace

- **One window, many images.** Every open image has a thumbnail at the top of the window, with `*` while it has
  unsaved changes; drag thumbnails to reorder them. Control-Tab and Control-Shift-Tab switch images; each keeps its
  own zoom and scroll position.
- **Floating panels** for Tools, History, Layers and Colors that fade, snap and remember where you put them.
- **The Tool Bar** under the title shows the options of the current tool, like Paint.NET's toolbar.
- **Status bar** with the pointer position, selection size, image size and zoom; **rulers** in pixels, inches or
  centimetres; a **pixel grid** at high zoom.
- **Colors panel** with primary and secondary colours, hex entry and the 96-colour palette. **More »** widens it to
  add RGB, HSV and alpha sliders; the compact form fits 13-inch screens. Palettes load and save as Paint.NET `.txt`
  files.

### Tools

| Tool | Key | What it does |
|---|---|---|
| Rectangle Select, Lasso Select, Ellipse Select | S | Select by shape, with Replace, Union, Exclude, Intersect and Xor (⌘, ⌥ and right-drag shortcuts) |
| Magic Wand | S | Select similar colours, with tolerance, contiguous or global flood, layer or image sampling |
| Move Selected Pixels, Move Selection | M | Move, scale with handles and right-drag to rotate the pixels or only the outline |
| Zoom, Pan | Z, H | Click or drag to zoom; drag to pan, or hold Space and drag with any tool |
| Paint Bucket | F | Fill similar colours, with tolerance, fill style and blend mode |
| Gradient | G | Linear, Linear Reflected, Linear Diamond, Radial, Conical and two spirals, in colour or transparency mode; drag the endpoints to change it after release (⏎ finishes, ⎋ cancels) |
| Paintbrush, Eraser, Pencil | B, E, P | Width, hardness, antialiasing, blend mode and fill style; pen pressure changes size, opacity or both, and Smoothing steadies strokes |
| Color Picker | K | Sample a pixel or an area, from the layer or the whole image (⌘) |
| Clone Stamp | L | ⌘-click a source, then paint |
| Recolor | R | Replace the secondary colour with the primary within a tolerance |
| Text | T | Text on its own text layer, with font, size, bold, italic, underline and alignment; click it again to edit. Arrow keys, selection, input methods and Writing Tools work |
| Line / Curve, Shapes | O | Lines with Bézier or spline handles, arrowheads and dashes; 40 shapes, outlined, filled or both, editable with handles until you commit |

### Layers and history

- **Every Layers menu command:** add, delete, duplicate, merge down, import from file, flip, rotate 180°,
  Rotate / Zoom, move, go to, and Layer Properties (F4) with name, visibility, blend mode and opacity.
- **14 blend modes:** Normal, Multiply, Additive, Color Burn, Color Dodge, Reflect, Glow, Overlay, Difference,
  Negation, Lighten, Darken, Screen and Xor. The GPU canvas and the CPU that saves your file blend identically.
- **Paint.NET 6.0's layer kinds:** layer groups (Group Layer ⌘G, Ungroup ⌥⌘G, drag and drop between groups);
  **text layers** that stay editable until you paint on them or choose Layers › Rasterize Text Layer; **layer
  masks** (Layers › Layer Mask: reveal all, hide all or from the selection; click the mask thumbnail and paint black
  to hide, white to reveal); and **adjustment layers** (Layers › New Adjustment Layer: 10 adjustments applied live to
  everything below; double-click to change).
- **Unlimited undo.** The History panel lists every step; click one to go back to it, and redo from there. Older
  steps are kept on disk, so long sessions use less memory.

### Image menu, adjustments and effects

- **Image:** Crop to Selection, Resize (Best Quality, Lanczos, Bilinear, Nearest Neighbor and Super Sampling, by
  percentage or size), Canvas Size with an anchor, flips, rotations, Flatten, Color Profile (assign or convert
  sRGB, Display P3, Adobe RGB and ProPhoto RGB), and **Properties** (⌥⌘I): the image's size and profile and the
  photo's camera, exposure, date, location, title, keywords and rating, with **Show in Maps** and **Remove
  Location**.
- **13 adjustments:** Auto-Level, Black and White, Brightness / Contrast, Curves, Exposure, Highlights / Shadows,
  Hue / Saturation, Invert Alpha, Invert Colors, Levels, Posterize, Sepia, Temperature and Tint.
- **48 effects** in Paint.NET's nine submenus: Artistic, Blurs, Color, Distort, Noise, Object, Photo, Render and
  Stylize. Dialogs open in their own window you can move anywhere, with a **Preview** checkbox that shows the result
  live on the canvas, and Effects › Repeat (⌘F) runs the last one again.

### AI Assist

The **AI Assist** menu's Select, Text, Photo and Layer submenus run on Apple's on-device models, on your Mac, with no
account. Its **Downloaded Models** submenu holds optional third-party models, kept apart. Paint.NET has no
equivalent, so these commands have their own menu and the others keep Paint.NET's layout. AI Assist is experimental:
check results before you save, or turn it off in the menu or in Settings › AI Assist.

- **Select:** Subject (⌥⌘A), Background, Main Subject Area, People, Faces, Animals, Text, Shapes, Documents and
  Barcodes and QR Codes. Selections are soft-edged and follow the Tool Bar's selection mode. On macOS 27, the Magic
  Wand's **Object (AI)** option selects the object you click or drag a box around (⇧-click adds a part, ⇧⌥-click
  removes one), and **Refine Selection Edge** snaps a rough selection to the object's edge.
- **Text:** Copy Text (⌥⌘T) copies the text in the image, or only the words inside the selection. **Translate
  Text** (macOS 15 or later) paints a translation on a new layer, matching each line's colours.
- **Photo:** Auto Enhance (exposure, colour and contrast in one step, with optional red-eye removal), Straighten
  (levels a tilted horizon, with an angle you can adjust), Suggest Crop, **Scan Document** (flattens a page, receipt
  or whiteboard photographed at an angle) and Pixelate Faces.
- **Layer:** Remove Background, **Remove Object** (fills the selection with texture from around it), New Layer from
  Subject and **Trace Outline** (draws the outlines of shapes on a new layer).
- **With Apple Intelligence:** **Describe an Edit** (⌥⌘E, macOS 26 or later) turns "warmer, with a soft vignette"
  into Paint.MAC's own adjustments and effects, previews them for you to approve and applies them as one step you can
  undo. **Describe Image** writes alt text and **Name Layer from Content** names a layer after what it shows
  (macOS 27). **Image Playground** adds a picture from Apple's Image Playground, and ShaderLab can write an effect
  from a description (experimental).
- **Downloaded Models** (optional; each is downloaded from Hugging Face only when you use it and accept its licence):
  **Object at Click** (SAM 2.1), **Scene** › Sky, Trees and Plants, Water, Buildings, Vehicles, Animals… and Category
  at Click (DETR), **Face Parts** › Hair, Skin, Eyes, Lips, Clothes… (face parsing), **Precise Cutout** (BiRefNet),
  **Remove Large Object** (LaMa), **Upscale Image 4×** and **Denoise** (Real-ESRGAN), **Deblur** (NAFNet),
  **Colorize** (DDColor), **Restore Faces** (GFPGAN), and **Lens Blur** and **New Layer from Depth Map** (Depth
  Anything V2). Each row shows its model and download size. The models are made by third parties and come without
  warranty: you use them at your own risk, under each model's own licence. They run on your Mac; Paint.MAC works the
  same without them.

<table>
  <tr>
    <td width="37%"><img src="docs/images/menu-ai-assist.jpg" alt="The AI Assist menu with its Select submenu open"><br><sub>AI Assist › Select</sub></td>
    <td width="63%"><img src="docs/images/menu-ai-assist-models.jpg" alt="AI Assist › Downloaded Models, each row showing its model and download size"><br><sub>AI Assist › Downloaded Models</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/model-download-prompt.jpg" alt="The licence and no-warranty prompt shown before a model downloads"><br><sub>Before a model downloads</sub></td>
    <td><img src="docs/images/describe-edit.jpg" alt="Describe an Edit listing three planned edits for approval"><br><sub>Describe an Edit: "warmer and more vivid, with a soft vignette"</sub></td>
  </tr>
</table>

### Files

| Format | Open | Save | Notes |
|---|---|---|---|
| Paint.MAC (.pmac) | ✓ | ✓ | Layers, groups, blend modes, text layers, masks, adjustment layers and colour profile; a [documented](docs/pmac-format.md) zip of PNGs and JSON |
| OpenRaster (.ora) | ✓ | ✓ | Layers, for exchange with Krita, MyPaint and GIMP |
| PNG, JPEG, HEIC, AVIF, TIFF, BMP, GIF, TGA | ✓ | ✓ | Saved flattened; JPEG puts transparency on white |
| DDS | ✓ | ✓ | Saved uncompressed |
| WebP, JPEG XL | ✓ | ✓ | Saving uses your own `cwebp` / `cjxl` (Settings › Plugins offers `brew install webp jpeg-xl`) |
| Camera RAW and every other format macOS reads | ✓ | | |
| Paint.NET (.pdn) | ✓ | | Best effort, with layers |

Also: **Print** (⌘P), **File › Acquire** from a scanner or camera through Image Capture, and **Import from iPhone or
iPad** with Continuity Camera. Embedded colour profiles are kept, and HDR images are tone-mapped on open.

**Photo metadata** is kept when you save: camera, date and location (EXIF, GPS and IPTC) and XMP (ratings,
keywords, captions, edit history and Lightroom settings), in JPEG, PNG, HEIC, AVIF, TIFF, WebP, JPEG XL and .pmac.
The orientation is reset to upright and the size follows crops and resizes. To save without it, clear **Keep photo
metadata** in the save panel, or use Image › Properties › Remove Location to drop just the location.

### Plugins

Paint.NET's Windows plugins can't run on a Mac, so Paint.MAC has its own. **Effects › ShaderLab** edits a short
Metal function with CodeLab-style comments that declare its controls (`@slider`, `@angle`, `@checkbox`, `@choice`,
`@color`), runs it on the open image and saves it as a `.pmeffect` plugin. Plugins in
`~/Library/Application Support/Paint.MAC/Effects` load without a restart, get the same generated dialog and live
preview as the built-in effects, and appear under Effects › Plugins. Settings › Plugins lists any that fail to load.

**Native plugins** (`.pmplugin`) can be written in any language: a folder with a `manifest.json` and an executable,
placed in the same Effects folder. Paint.MAC builds the dialog from the manifest and runs the plugin as its own
process, so it needs no special signing and can't crash the app.

### Diagnostics

**Settings › Diagnostics** copies a short system report and can turn on a **Debug menu**. Its **AI › Check AI
Models…** runs every model AI Assist uses (Apple Intelligence, Image Playground, Vision, Core Image, translation and
the optional models) on built-in test images and lists what passed, what isn't available on this Mac and why, with
the exact error codes. If an AI Assist command fails, copy or save that report and attach it to an issue. The
Debug menu also makes test images of any size, shows Image Info (layers, memory and history), and opens
Paint.MAC's folders in Finder.

<img src="docs/images/ai-model-check.jpg" width="520" alt="Check AI Models listing each Apple Intelligence check with its result">

### Updates

- **Check for Updates** (Paint.MAC menu) asks GitHub for the latest release and shows what's new. Installed with
  Homebrew? **Update in Terminal** runs `brew upgrade --cask paintdotmac` for you. Downloaded? **Download** opens the
  release. Skip a version or be reminded later.
- **Automatic checks are opt-in:** once a day, with a bar under the window title when a new version is out. Turn
  them on with the box on the first-run license prompt or in **Settings › Updates**. About shows when Paint.MAC
  last checked, or that an update is available.
- A check sends nothing about you or your Mac (see [Privacy](#privacy-and-files)).

<img src="docs/images/update-bar.jpg" alt="The update bar under the window title">

## Keyboard shortcuts

Paint.NET's shortcuts, with ⌘ for Ctrl. Help › Keyboard Shortcuts lists them all, with a filter.

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| ⌘N, ⌘O, ⌘S | New, Open, Save | ⇧⌘S, ⌥⌘S | Save As, Save All |
| ⌘Z, ⇧⌘Z or ⌘Y | Undo, Redo | ⌘A, ⌘D, ⌘I | Select All, Deselect, Invert Selection |
| ⌘C, ⇧⌘C | Copy, Copy Flattened | ⌘V, ⇧⌘V, ⌥⌘V | Paste, into New Layer, into New Image |
| ⌘+, ⌘−, ⌘B, ⌘0 | Zoom in, out, to window, actual size | ⌘', ⌥⌘R | Pixel grid, rulers |
| ⌘R, ⇧⌘R | Resize, Canvas Size | ⇧⌘X, ⇧⌘F | Crop to Selection, Flatten |
| ⌥⌘I | Image Properties | | |
| ⇧⌘N, ⇧⌘D | Add New Layer, Duplicate Layer | ⌃⌘M, F4 | Merge Layer Down, Layer Properties |
| ⌘G, ⌥⌘G | Group, Ungroup | ⌘F | Repeat last effect |
| F5–F8 or ⌘1–⌘4 | Tools, History, Layers, Colors | ⌃Tab, ⌃⇧Tab | Next, previous image |
| X | Swap primary and secondary colours | [ and ] | Brush smaller, larger |

The letters in the [Tools](#tools) table pick a tool; pressing a letter again cycles through the tools that share it.
In Settings › Interface, **Paint.NET delete keys** makes Delete fill the selection and Forward Delete erase it.

## Screenshots

Every window, with a caption, is in the [screenshot tour](docs/screenshots.md). The sample pictures were drawn for
these screenshots, and the commit hashes in About are covered with a grey bar.

<table>
  <tr>
    <td width="33%"><a href="docs/screenshots.md#selections"><img src="docs/images/magic-wand.jpg" alt="Magic Wand selection"></a><br><sub>Magic Wand selection</sub></td>
    <td width="33%"><a href="docs/screenshots.md#shapes"><img src="docs/images/shapes-tool.jpg" alt="A shape with its handles"></a><br><sub>Shapes, editable until committed</sub></td>
    <td width="33%"><a href="docs/screenshots.md#layer-properties"><img src="docs/images/layer-properties.jpg" alt="Layer Properties"></a><br><sub>Layer Properties</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots.md#adjustments"><img src="docs/images/adjust-curves.jpg" alt="Curves"></a><br><sub>Curves</sub></td>
    <td><a href="docs/screenshots.md#adjustments"><img src="docs/images/adjust-hue-saturation.jpg" alt="Hue / Saturation"></a><br><sub>Hue / Saturation</sub></td>
    <td><a href="docs/screenshots.md#effects"><img src="docs/images/effect-dialog-preview.jpg" alt="The Clouds dialog in its own window with the Preview checkbox"></a><br><sub>An effect dialog, with Preview</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots.md#menus"><img src="docs/images/menu-adjustments.jpg" alt="Adjustments menu"></a><br><sub>Adjustments menu</sub></td>
    <td><a href="docs/screenshots.md#menus"><img src="docs/images/menu-effects.jpg" alt="Effects menu"></a><br><sub>Effects menu</sub></td>
    <td><a href="docs/screenshots.md#shaderlab"><img src="docs/images/shaderlab.jpg" alt="ShaderLab"></a><br><sub>ShaderLab</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots.md#new-image-and-resize"><img src="docs/images/new-image.jpg" alt="New Image"></a><br><sub>New Image</sub></td>
    <td><a href="docs/screenshots.md#new-image-and-resize"><img src="docs/images/resize-image.jpg" alt="Resize Image"></a><br><sub>Resize Image</sub></td>
    <td><a href="docs/screenshots.md#colors"><img src="docs/images/colors-more.jpg" alt="Colors panel with More"></a><br><sub>Colors, with More</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots.md#settings"><img src="docs/images/settings-interface.jpg" alt="Settings"></a><br><sub>Settings</sub></td>
    <td><a href="docs/screenshots.md#keyboard-shortcuts"><img src="docs/images/keyboard-shortcuts.jpg" alt="Keyboard Shortcuts"></a><br><sub>Keyboard Shortcuts</sub></td>
    <td><a href="docs/screenshots.md#about"><img src="docs/images/about.jpg" alt="About Paint.MAC"></a><br><sub>About</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots.md#updates"><img src="docs/images/update-window.jpg" alt="Software Update"></a><br><sub>Software Update</sub></td>
    <td><a href="docs/screenshots.md#updates"><img src="docs/images/settings-updates.jpg" alt="Settings: Updates"></a><br><sub>Settings › Updates</sub></td>
    <td><a href="docs/screenshots.md#first-launch"><img src="docs/images/license-prompt.jpg" alt="License prompt"></a><br><sub>First launch</sub></td>
  </tr>
  <tr>
    <td><a href="docs/screenshots.md#image-properties"><img src="docs/images/image-properties.jpg" alt="Image Properties with camera, exposure, date and location"></a><br><sub>Image Properties</sub></td>
    <td></td>
    <td></td>
  </tr>
</table>

## Privacy and files

Paint.MAC has **no telemetry, analytics or accounts**. AI Assist runs on your Mac and Paint.MAC uploads nothing.
Paint.MAC's own network requests are the update check, made when you choose Check for Updates or, if you turned
it on, once a day, and downloading an optional model when you agree to it (a command's offer, or Install in Settings › Plugins). macOS itself may download Apple's models for some AI Assist commands, as listed below. Help › Paint.MAC on GitHub opens this page in your
browser.

| Access | When | Why |
|---|---|---|
| Files you open or save | When you choose them | Standard macOS open and save panels |
| Clipboard | When you paste, and when File › New checks the clipboard image's size | macOS may ask once whether Paint.MAC can paste from another app |
| Camera or scanner | Only through File › Acquire | Handled by macOS (Image Capture, Continuity Camera) |
| Network (updates) | Only when you choose Check for Updates, or once a day if you switch on **Check for updates automatically** (off unless you tick it) | Asks GitHub's public API for the latest release of this repository. No account, identifier or details about your Mac are sent; GitHub sees your IP address, as with any download |
| Network (Apple models) | The first time you use the Magic Wand's Object mode or Refine Selection Edge (macOS 27), or translate into a language that isn't on your Mac | macOS downloads Apple's object selection model once; for translation, macOS asks before downloading a language. Paint.MAC sends nothing |
| Network (optional models) | Only when you accept a model's licence: a command's download prompt, Install in Settings › Plugins, or automatic downloads for a model whose licence you accepted before | Downloads the model from its official Hugging Face repository. Nothing about you or your images is sent |
| Apple Intelligence | Describe an Edit, Describe Image, Name Layer from Content, ShaderLab's writer | Apple's on-device language model, if Apple Intelligence is turned on. New Layer from Image Playground uses Apple's Image Playground, which may run on Apple's Private Cloud Compute |
| Terminal | Only when you click **Update in Terminal** (Homebrew installs) | Opens Terminal with `brew upgrade --cask alexd-gh/tap/paintdotmac`, so you see every step |

**Files it writes:**

| Location | Contents |
|---|---|
| `~/Library/Preferences/com.region03.paintdotmac.plist` | Settings, panel positions and visibility, the last New Image size, the Colors panel's More state, license acceptance, update choices (automatic checks, last check, skipped version) and the last release seen |
| `~/Library/Application Support/Paint.MAC/Effects/` | Your `.pmeffect` and `.pmplugin` plugins |
| `~/Library/Application Support/Paint.MAC/Components/` | Optional models you installed |
| `~/Library/Saved Application State/com.region03.paintdotmac.savedState` | Window state kept by macOS |

`brew uninstall --zap` deletes all of these.

## Known limits

Paint.MAC aims at Paint.NET 5.2's feature set; this is where it differs today.

- **Effects are approximations.** The 48 effects follow Paint.NET's controls and behaviour but are clean-room
  implementations, so their output isn't pixel-identical. They run on the CPU, in parallel, with a live preview.
- **8 bits per channel.** Layers are 8-bit RGBA (compositing is 32-bit floating point). HDR images are tone-mapped to
  standard range on open.
- **WebP and JPEG XL** are saved only when `cwebp` / `cjxl` are installed, JPEG XR isn't supported (macOS has no
  codec), and DDS is saved uncompressed.
- **Paint.NET .pdn files** open on a best-effort basis; save them as .pmac or OpenRaster to keep the layers.
- **Not yet:** re-editing a rectangle selection after release and a histogram in Levels.

How it works is in the [technical overview](docs/technical-overview.md).

## Support

Found a problem or have an idea? [Open an issue](https://github.com/alexd-gh/paint-dot-mac/issues) with your macOS
version, your Mac model and the Paint.MAC version shown in Paint.MAC › About Paint.MAC.

## License

Paint.MAC is freeware: free for personal, non-commercial use in the United States. It's provided as is, without
warranty, and the author is not liable for any direct or indirect damage. It collects no personal information. The
full text is in [LICENSE](LICENSE), on first launch and under Paint.MAC › About Paint.MAC › License…. The source code is not
published or licensed.

## Release history

See [CHANGELOG.md](CHANGELOG.md).
