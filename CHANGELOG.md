# Changelog

Paint.MAC's releases, newest first. Each release's notes are also on its [Releases](https://github.com/alexd-gh/paint-dot-mac/releases) page.

## 0.9.4 — 2026-12-03

- **Resizable panels.** The Tools, History, Layers and Colors panels resize from any edge or corner, like normal
  windows. Tools rearranges its buttons to the shape you give it, from one column to one row, and fits itself to the
  grid when you let go. The Colors palette and the History and Layers lists use the extra room, and sizes are
  remembered.

## 0.9.3 — 2026-12-03

- **Smooth panel dragging.** Dragging the Tools, Layers, Colors or History panel no longer jerks or slips back as it
  moves. A panel still snaps back inside the canvas when you drop it, and still moves with the main window.

## 0.9.2 — 2026-12-03

Photo metadata is kept when you save, and a new Image › Properties window shows it.

- **Photo metadata survives a save.** Opening a photo and saving it again keeps its camera, date and location tags
  (EXIF, GPS and IPTC) and its XMP: ratings, keywords, captions, edit history and Lightroom/Camera Raw settings. This
  works for JPEG, PNG, HEIC, AVIF, TIFF, WebP, JPEG XL and .pmac. The orientation is reset to upright, because the
  picture is already turned the right way, and the size follows crops and resizes. A **Keep photo metadata** box in
  the save panel saves without it.
- **Image › Properties** (⌥⌘I) shows the file, size, layers and colour profile, and the photo's camera and lens,
  exposure, date taken, location, title, caption, keywords, rating and copyright. **Show in Maps** opens the spot in
  Maps, and **Remove Location** drops the GPS position and place names so the next save leaves them out.
- **WebP and JPEG XL keep colour profiles.** A Display P3 or Adobe RGB image saved as WebP or JPEG XL used to show
  the wrong colours; the profile is now embedded.
- **Steadier panels.** Dragging the Tools, Layers, Colors or History panel no longer makes it flicker, and a panel
  dropped near an edge slides to the margin.

## 0.9.1 — 2026-12-03

- **A narrower Downloaded Models menu.** Each row's badge now shows the model's short name and size, or a tick once
  it's installed ("SAM 2.1 · 94 MB", "Real-ESRGAN ✓"), and the no-warranty note wraps onto two lines, so the menu is
  about a third narrower without the wide gap between commands and models.

## 0.9 — 2026-12-03

Movable dialogs with a Preview switch, a tidier AI Assist menu, and eight new optional AI models.

- **Movable dialogs.** Every command dialog opens in its own titled window that you can drag anywhere, even to another
  screen, instead of a sheet over the image; the next one opens where you left the last. A **Preview** checkbox in
  adjustments, effects, adjustment layers, Layer Properties, Rotate/Zoom and Color Profile shows the result on the
  canvas or the original. **Straighten** now lets you adjust the angle and choose whether to crop the corners, and
  **Describe an Edit** previews its plan before you apply it.
- **AI Assist, reorganised.** Select, Text, Photo and Layer submenus run only on Apple's models; a separate
  **Downloaded Models** submenu holds everything that needs a third-party model. The menu is down from 33 rows to 11.
- **More to select.** Select › Background, Main Subject Area, Animals, Documents and Barcodes and QR Codes.
- **Eight new optional models**, each downloaded from Hugging Face only when you use it and accept its licence:
  **Object at Click** (SAM 2.1: click anything to select it), **Scene** (DETR: Sky, Trees and Plants, Water,
  Buildings, Vehicles, Animals and more, or Category at Click), **Face Parts** (Hair, Skin, Eyes, Lips, Clothes…),
  **Precise Cutout** (BiRefNet), **Remove Large Object** (LaMa), **Deblur** (NAFNet), **Colorize** (DDColor) and
  **Restore Faces** (GFPGAN). Downloads are pinned to a fixed version and checked against published checksums.
- **Third-party warning.** Before any model downloads, Paint.MAC says it's made by a third party, comes without
  warranty and is used at your own risk, and that downloading accepts the model's licence, with a link to review it.
  The app's license is now version 2, with a section on third-party components, so you're asked to accept it again.

## 0.8 — 2026-12-02

Optional AI models are easier to get.

- **Download when needed.** Upscale Image 4×, Denoise, Lens Blur and New Layer from Depth Map offer to download their
  model the first time you use them. The offer shows the model's size, licence and source; a progress sheet with
  Cancel follows, and the command runs as soon as the model is ready.
- **Or automatically.** Tick "Download models automatically when a command needs one" in the offer or in
  Settings › Plugins to skip the question. Menu tooltips say when a command will download first.

## 0.7 — 2026-12-02

Paint.NET 6.0's layer kinds, closer tools, plugins in any language, optional AI models and a way to check AI Assist on
any Mac. (0.6 was skipped.)

- **Text layers:** the Text tool puts text on its own layer, and clicking it again reopens it for editing, with the
  arrow keys, selection, input methods and Apple's Writing Tools. Layers › Rasterize Text Layer turns it into pixels.
- **Layer masks** (Layers › Layer Mask): reveal all, hide all or from the selection; click the mask thumbnail and
  paint black to hide, white to reveal. Masks move with their layer through rotate, flip, crop and resize.
- **Adjustment layers** (Layers › New Adjustment Layer): 10 adjustments applied live to everything below; double-click
  one to change it. All three are saved in .pmac (older files still open).
- **Tools:** gradients stay editable after release (drag an endpoint; ⏎ finishes, ⎋ cancels). Brushes get a
  Pressure choice (size, opacity or both) and Smoothing, the Eraser a fill pattern, and Shapes grow from 20 to 40.
  Move Pixels' handles turn with a rotated selection.
- **Workspace:** drag thumbnails to reorder open images. Older History steps are kept on disk, so long sessions use
  less memory. New Settings: Tools (save the Tool Bar as startup defaults), Pen & Tablet (pressure curve),
  Color (canvas colour management, convert to sRGB on open) and History steps in memory.
- **Native plugins:** a `.pmplugin` folder (a manifest and an executable in any language) appears in the Effects menu
  with a generated dialog and live preview, and runs as its own process.
- **Optional models** in Settings › Plugins, installed only when you click Install: Upscale Image 4× and Denoise
  (Real-ESRGAN), Lens Blur and New Layer from Depth Map (Depth Anything V2). Images save as **WebP and JPEG XL** when
  `cwebp` / `cjxl` are installed.
- **Check AI Models:** Settings › Diagnostics › Show Debug menu, then Debug › AI › Check AI Models…, runs every model
  AI Assist uses on built-in test images and gives a report with the exact errors, to attach to an issue (for example
  when a Mac says "Apple Intelligence is still getting ready"). The Debug menu also makes test images of any size and
  shows Image Info.

## 0.5 — 2026-12-02

New images now start at **Full HD (1920 × 1080)** instead of 800 × 600, and you can pick your own default.

- **Settings › Canvas › New images** sets the size and background of the blank image at launch and of File › New.
  Choose a preset (Classic 800 × 600, HD, Full HD, QHD, 4K UHD, 5K, 6K or 8K UHD) or type a custom size, switch
  between landscape and portrait, and see how much memory each image will need.
- **File › New** starts from that default, or from the clipboard image's size when there is one. New **Default** and
  **Presets** buttons change the size for one image without touching the setting.

## 0.4 — 2026-12-02

More AI Assist tools. Everything runs on your Mac with Apple's on-device models, and AI Assist is marked
experimental: check results before you save, or turn it off in the menu or Settings › AI Assist.

- **Object Select** (macOS 27). The Magic Wand's new **Object (AI)** option selects the object you click, or the one
  inside a box you drag; ⇧-click adds a part and ⇧⌥-click removes one. **Refine Selection Edge** snaps a rough
  selection to the object's edge. macOS downloads Apple's model the first time.
- **Remove Object** fills the selection with texture from around it, so a selected object disappears.
- **Describe an Edit** (⌥⌘E, Apple Intelligence, macOS 26 or later). Type "warmer and darker" and Apple Intelligence
  picks Paint.MAC's own adjustments and effects; you see the list before anything changes, and it's one step to undo.
- **Translate Text** (macOS 15 or later) paints a translation of the text in the image on a new layer, in each
  line's colours. macOS asks before downloading a language.
- **Scan Document** flattens a page, receipt or whiteboard photographed at an angle, optionally cleaned up for reading.
- **Select Shapes** selects every clear shape, and **Trace Outline** draws their outlines on a new layer.
- **Describe Image** writes alt text and **Name Layer from Content** names the active layer (macOS 27, Apple
  Intelligence).
- **New Layer from Image Playground** adds a picture from Apple's Image Playground sheet.
- **ShaderLab** can write an effect from a description, retrying with the compiler's messages (experimental).
- **About AI Assist** lists what each command runs on, and **Turn Off AI Assist** hides the menu.

Also fixed: File › New no longer crashes the first time it's used.

## 0.3 — 2026-12-02

A new **AI Assist** menu, between Layers and Adjustments. Everything in it runs on Apple's built-in Vision and Core
Image models on your Mac: nothing is downloaded or uploaded, and there's no account.

- **Select Subject** (⌥⌘A), **Select People** and **Select Faces** make soft-edged selections that follow the Tool
  Bar's selection mode, so you can add to or subtract from what you have.
- **Live Text.** **Copy Text** (⌥⌘T) copies the text in the image, or only the words inside your selection.
  **Select Text** selects every line of text, ready to blur or redact.
- **Photo fixes.** **Auto Enhance** fixes exposure, colour and contrast in one step, with optional red-eye removal.
  **Straighten** levels a tilted horizon and can crop the empty corners. **Suggest Crop** selects what people will
  look at.
- **Layers.** **Remove Background** keeps only the subject of the active layer, **New Layer from Subject** copies it
  onto a new layer, and **Pixelate Faces** hides every face, for sharing screenshots and photos.

Edit, Image, Layers and Adjustments keep only Paint.NET's own commands. AI Assist needs macOS 14 Sonoma, like the
rest of Paint.MAC.

## 0.2 — 2026-12-02

Paint.MAC can now tell you when a new version is out.

- **Check for Updates.** Paint.MAC › Check for Updates… shows whether a newer release is available, with what's
  new. Installed with Homebrew? **Update in Terminal** runs `brew upgrade --cask` for you; otherwise **Download**
  opens the release. Skip a version or be reminded later.
- **Automatic checks are opt-in.** Once a day, with a bar under the window title when a new version is out. New
  installs get an unticked box on the first-run license prompt; if you already have Paint.MAC, turn it on in
  **Settings › Updates**. A check sends nothing about you or your Mac.
- **About** shows when Paint.MAC last checked, or that an update is available.

## 0.1.1 — 2026-12-02

Fixes for the first-run license prompt.

- **Scrolling the license no longer hangs.** Scrolling it with a trackpad or mouse wheel made Paint.MAC stop
  responding (spinning cursor); it now scrolls normally.
- **The panels appear after you accept.** Tools, History, Layers and Colors stayed hidden behind the window after
  Accept; they now show as usual.

## 0.1 — 2026-12-02

First public release.

- **The whole Paint.NET-style workspace:** one window for many images, floating Tools, History, Layers and Colors
  panels, all 19 tools, unlimited undo, layers with 14 blend modes and layer groups, the Image menu, 13 adjustments
  and 48 effects with live preview, and many file formats, including layered .pmac and OpenRaster.
- **GPU shader plugins:** write one in Effects › ShaderLab and save it as a `.pmeffect` plugin; plugins load
  without a restart.
- **About Paint.MAC** (also Help › What's New) shows the version, build number and what changed, and Help ›
  Paint.MAC on GitHub opens this page.
- **License:** Paint.MAC is freeware for personal, non-commercial use in the United States, provided as is. The
  first launch asks you to read the license to the end and accept it; About › License… shows it again.
- **Signed and notarized** universal app (Apple silicon and Intel) for macOS 14 Sonoma or later, installable with
  `brew install --cask alexd-gh/tap/paintdotmac`.
