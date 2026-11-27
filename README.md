# Attractor Plate · Fractal Atlas

Hunt for strange attractors in your browser. Thirty random numbers define a 3D quadratic map; the app keeps drawing random sets until one is chaotic and fills enough space to be worth looking at. Every find has a **seed** and a **coefficient range**, and those two numbers let anyone re-make the exact same shape.

Works on phone and desktop, installs as an app, and runs offline.

## What it does

- **Find**: random search in a background thread, with a live count and a cancel button
- **Turn and zoom**: drag to rotate, pinch (or Ctrl + scroll) to zoom, double-tap to reset
- **Your finds**: the last 50 plates stay on your device; "Keep" protects favourites
- **Share**: makes a 1080 × 1350 card (plate, number, seed, range) plus a link that opens that exact plate
- **Save**: PNG up to 4000 × 4000 with an optional credit line, and a text file with everything needed to reproduce the plate
- **Learn**: a plain-language explainer of attractors, chaos and how the program works
- Light and dark mode, six ink colours, keyboard shortcuts on desktop

## Put it on GitHub Pages

1. Create a new **public** repository, for example `attractor-plate`.
2. Open this folder, select everything inside it (Ctrl+A), and drag it onto *Add file → Upload files*, then commit. Dragging is the only way to bring the `fonts/` and `icons/` folders along, because the "choose your files" button only picks single files. Drag the contents, not the folder itself, so `index.html` ends up at the top of the repo.
3. *Settings → Pages → Build and deployment*: Source **Deploy from a branch**, Branch **main**, folder **/ (root)**, Save.
4. After a minute the app is live at `https://YOUR-USERNAME.github.io/attractor-plate/`.
5. Open that address on your phone and choose **Install** (Chrome) or **Share → Add to Home Screen** (Safari).

The share card and share links pick up the address automatically. Nothing to configure.

## Updating

Upload the changed files over the old ones. The page is fetched fresh whenever there is a connection, so visitors get the new version on their next visit. Only edit `VERSION` in `sw.js` if you rename or delete files.

## Make it yours

The top of the script in `index.html` has three lines:

```js
const ARTIST      = "Fractal Atlas";
const HANDLE      = "@fractal_atlas_3d";
const IMG_LICENSE = "CC BY-NC 4.0";
```

Everything on the page, the credit line and the share card follow from those.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: layout, styles and code |
| `manifest.json` | Makes it installable |
| `sw.js` | Offline support |
| `icons/` | App icons (rendered from seed 626984450, range 1.20) |
| `fonts/` | Zilla Slab and IBM Plex, bundled so the app needs no network |

## Reproducing a plate

Enter the seed **and** set the coefficient range to match. The seed alone does not give the same attractor.

## Licence

See `LICENSE`. In short: images made with the app are CC BY-NC 4.0, the code is all rights reserved, the fonts are under the SIL Open Font License. The method itself is ordinary mathematics and belongs to nobody.
