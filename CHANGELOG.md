# Changelog

Paint.MAC's releases, newest first. Each release's notes are also on its [Releases](https://github.com/alexd-gh/paint-dot-mac/releases) page.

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
