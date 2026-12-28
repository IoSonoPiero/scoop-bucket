# Scoop bucket for EyeCanSee

**EyeCanSee. Photos, videos, 3D, CAD and PDFs: one program.**

[EyeCanSee](https://eyecansee.app/) is a multimedia manager for Linux and Windows. One place to manage your photos, videos, 3D models, CAD drawings and PDFs, wherever they are: view, edit, convert and organize them, on computers, disks, servers and phones. Free and open source (GPL-3.0-or-later). Images and PDFs can be printed, one or many at once.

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

Settings, thumbnails and downloaded components stay in `%APPDATA%\eyecansee` and `%LOCALAPPDATA%\eyecansee`.

The manifest is updated automatically when a new version of EyeCanSee is released. Problems with EyeCanSee itself go to its [issues](https://github.com/IoSonoPiero/eyecansee/issues).
