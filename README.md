<h2 align="center">Zed Preview AppImage</h2>
<p align="center">Unofficial, community-maintained AppImage packaging for the <strong>Zed Preview</strong> channel.</p>

[![Zed AppImage release](https://github.com/lavilao/Zed-AppImage/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/lavilao/Zed-AppImage/actions/workflows/release.yml)

## Get Started

#### [Download the latest release](https://github.com/lavilao/Zed-AppImage/releases/latest)

**Important:** The GitHub release is a regular (non-prerelease) release of this AppImage project. However, the Zed binary bundled inside it is from the **Zed Preview channel**, not the official Zed Stable channel. In other words, “stable release” refers only to the publication status of this AppImage release on GitHub; it does not mean that the packaged Zed application is the Stable build.

- Packages the Zed Preview build.
- Supports updating the AppImage.

### Executing
#### File Manager
Double-click the `*.AppImage` file and you are done!

> In normal cases, the above method should work, but in some cases you
> need mark file as executable. You can do this using File manager -> right click > Properties > Allow Execution,
> or by terminal issuing command `chmod +x Zed-*.AppImage`

#### Desktop integration
On first launch the AppImage installs its `.desktop` entry and icon into
`~/.local/share`, so Wayland compositors can associate the Zed window with
the correct icon. Set `NO_DESKTOP_INTEGRATION=1` to skip this.

#### Appimaged
The AppImage already performs desktop integration on first launch. If you
prefer appimaged, disable the built-in integration with
`NO_DESKTOP_INTEGRATION=1` ==> [download appimaged](https://github.com/probonopd/go-appimage/tree/master/src/appimaged)

#### Terminal
```bash
chmod +x Zed-*.AppImage
./Zed-*.AppImage
```

#### Official source code
The official source code of Zed is available at:
https://github.com/zed-industries/zed
