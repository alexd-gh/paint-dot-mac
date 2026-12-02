# Changelog

Paint.MAC's releases, newest first. Each release's notes are also on its [Releases](https://github.com/alexd-gh/paint-dot-mac/releases) page.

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
