<h2 align="center">Zed AppImages</h2>
<p align="center">Unofficial, community-maintained AppImage packaging for the <strong>Zed Stable</strong> and <strong>Zed Preview</strong> channels.</p>

[![Zed AppImage release](https://github.com/lavilao/Zed-AppImage/actions/workflows/release.yml/badge.svg?branch=main)](https://github.com/lavilao/Zed-AppImage/actions/workflows/release.yml)

## Downloads

| Channel | Download |
| --- | --- |
| **Stable** | [Latest Stable AppImage](https://github.com/lavilao/Zed-AppImage/releases/tag/stable) |
| **Preview** | [Latest Preview AppImage](https://github.com/lavilao/Zed-AppImage/releases/tag/preview) |

Stable and Preview are published as separate GitHub releases and separate AppImage files. Their upstream application IDs are preserved, allowing both channels to coexist without replacing each other's desktop integration.

## Executing

#### File Manager
Double-click the `*.AppImage` file and you are done!

> In normal cases, the above method should work, but in some cases you
> need mark file as executable. You can do this using File manager -> right click > Properties > Allow Execution,
> or by terminal issuing command `chmod +x Zed_*.AppImage`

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
chmod +x Zed_*.AppImage
./Zed_*.AppImage
```

#### Official source code
The official source code of Zed is available at:
https://github.com/zed-industries/zed
