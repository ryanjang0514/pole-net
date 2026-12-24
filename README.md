# Pole Net

A design tool for sticker-skin sculptures of New York street objects — the stickers stay, the object goes.

Pick an object (lamp pole, bent utility box, litter basket), drag solid-colour stickers straight onto the 3D model, and export files for metal or plastic fabrication.

**Live:** open `index.html` (or the GitHub Pages site for this repo).

## What it does
- **Objects** — real-size pole (square base, collar, 3 m shaft), bent box (hook / arch, or traced from a street photo), NYC litter basket. Every dimension is editable.
- **Stickers** — rectangle, circle, triangle, your own shapes (point editor, polygon, star, blob) or **any SVG** (holes and multi-part shapes kept). Size, ratio, rotation, corner radius, colour; "same colour for all".
- **Wraps like a real sticker** — a sticker that runs past an edge continues onto the neighbouring face.
- **Pole on/off** — hide the object and see only the sticker skin.

## Fabrication exports
| Export | Files | For |
|---|---|---|
| Sticker parts | one DXF per sticker (CUT + BEND layers), overview DXF, BOM CSV | laser / waterjet (e.g. SendCutSend) |
| Flat pattern | DXF per face + SVG (stickers, cut, bend, colour layers) | sheet fabrication, paint masks |
| 3D model | STL (Z-up, watertight) + OBJ/MTL with colours | 3D printing, quoting, renders |

Bends are exact: parts that wrap a corner are split on the crease and mitred, so the plate keeps its full thickness and folds in one clean line.

## Offline
`offline/` holds a copy that loads three.js from its own folder — see `offline/README.txt`. Project files (`Save project` / `Open project`) work in both.

Built with three.js r128. No build step.
