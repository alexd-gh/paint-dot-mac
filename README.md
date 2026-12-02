# Paint.MAC

**A native macOS raster image editor with Paint.NET's workflow.** One window for many images, floating Tools,
History, Layers and Colors panels, all 19 tools, undoable history, layers with 14 blend modes and layer groups,
13 adjustments and 48 effects, and hot-loaded GPU shader plugins. Built with Swift, AppKit and Metal.

This repository holds Paint.MAC's release downloads, documentation and issue tracker. The app's source code is not
published. The Homebrew cask lives in the shared tap [alexd-gh/homebrew-tap](https://github.com/alexd-gh/homebrew-tap).

> Not affiliated with Paint.NET or dotPDN LLC.

| | |
|---|---|
| Latest version | No release yet |
| Requires | macOS 14 Sonoma or later |
| Runs on | Apple silicon and Intel (universal app) |
| Author | [lxndrdndkv](https://github.com/lxndrdndkv) |

## Install

Once the first release is out:

```bash
brew install --cask alexd-gh/tap/paintdotmac
```

If Homebrew refuses to load a cask from an untrusted tap, trust the tap first with `brew trust alexd-gh/tap`.

Without Homebrew, download `Paint.MAC-<version>.zip` from [Releases](https://github.com/alexd-gh/paint-dot-mac/releases),
unzip it and drag **Paint.MAC** to Applications.

| Task | Command |
|---|---|
| Update | `brew upgrade --cask paintdotmac` |
| Uninstall | `brew uninstall --cask paintdotmac` |
| Uninstall and delete settings and plugins | `brew uninstall --zap --cask paintdotmac` |

## Release history

See [CHANGELOG.md](CHANGELOG.md).
