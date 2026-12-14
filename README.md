# NeonForge in a web browser

This repository hosts the WebAssembly build of NeonForge, a 3D solid modeller, so it can be opened in a browser through GitHub Pages.

Requirements: Chrome or Edge 137+, Firefox 153+, or Safari 27+.

## Contents

| Path | What it is |
|---|---|
| `index.html`, `NeonForge.js`, `NeonForge.wasm`, `qtloader.js` | The compiled app |
| `source/NeonForge-source.zip` | The complete source that this build was made from, including the build script (`scripts/web/build-web.sh`) and the browser notes (`docs/README-Web.md`) |

## Licences

NeonForge is released under the MIT License (`LICENSE-NeonForge.txt`).

`NeonForge.wasm` statically links the following libraries:

- **Qt 6.12.1** (qtbase), under the GNU LGPL v3. Source: https://code.qt.io/cgit/qt/qtbase.git, tag `v6.12.1`.
- **Open CASCADE Technology 8.0.2**, under the GNU LGPL v2.1 with the Open CASCADE Exception. Source: https://github.com/Open-Cascade-SAS/OCCT, tag `V8_0_2`. The build applies one patch, `scripts/web/occt-no-signal-conversion.patch`, which is included in the source zip.
- **FreeType**, under the FreeType License.

To rebuild the app against your own versions of these libraries, run `scripts/web/build-web.sh` from the source zip.

The interface font is Selawik, under the SIL Open Font License (`resources/web/fonts/Selawik-OFL.txt` in the source zip).
