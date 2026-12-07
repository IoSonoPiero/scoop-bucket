# Scoop bucket for EyeCanSee

[EyeCanSee](https://eyecansee.app/) is a free, open source (GPL-3.0-or-later) viewer and manager for photos, videos, 3D models and CAD drawings, with an image editor.

This [Scoop](https://scoop.sh) bucket installs the portable Windows version, the same zip published on the [EyeCanSee releases](https://github.com/IoSonoPiero/eyecansee/releases) page.

## Install

```pwsh
scoop bucket add iosonopiero https://github.com/IoSonoPiero/scoop-bucket
scoop install iosonopiero/eyecansee
```

## Update and remove

```pwsh
scoop update eyecansee
scoop uninstall eyecansee
```

Settings, thumbnails and downloaded components stay in `%APPDATA%\eyecansee` and `%LOCALAPPDATA%\eyecansee`, and `scoop uninstall` does not remove them.

The manifest is updated automatically when a new version of EyeCanSee is released. Problems with EyeCanSee itself go to its [issues](https://github.com/IoSonoPiero/eyecansee/issues).
