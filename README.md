# SINOPTEK · Free 3D sample symbols for Niagara

Three equipment symbols in SVG, ready for Px graphics: a pump, a 2-way valve and a boiler (cutaway).
One SVG per state. Running states are animated inside the SVG itself, so you change state by changing the image.

| Symbol | Files | States |
|---|---|---|
| Pump | `pump-<state>.svg` | `stopped`, `running`, `alarm` |
| 2-way valve | `valve-2way-<state>.svg` | `closed`, `25`, `50`, `75`, `open`, `alarm` |
| Boiler (cutaway) | `boiler-<state>.svg` | `stopped`, `running`, `alarm` |

## Install

1. Copy the folder `px/SinoptekSample` into the station file space, so the files end up in `^px/SinoptekSample/`.
2. Open `SinoptekSample.palette` in the Workbench palette side bar and drag the pieces onto your Px page.
3. Bind the `image` property of the `Picture` to your point to switch between state files.

Use a `Picture` widget with scale `fitRatio`: it is the widget that scales the SVG.

The animation is SVG/SMIL: it plays in HTML5 views and browsers. Depending on the Niagara version, a Px page opened in Workbench may show the SVG still; the state images work the same either way.

![Sample heating loop](preview.png)

## About

Made by SINOPTEK. The full libraries (boilers, chillers, modular AHU, pumps, heat exchangers, sensors, animated piping, lighting,
industrial processes, ISA-101 High-Performance, network/data centre, signalling) launch in January 2027:
https://sinoptek.com · comercial@sinoptek.com

## Licence

MIT, see `LICENSE.txt`. Free to use, modify and share, including in commercial projects.

SINOPTEK is independent of Tridium. Niagara is a trademark of its owner.
