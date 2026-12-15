# Moonblade

A 3D shooter that runs in the browser. You play an astronaut on a Moon base station with Earth hanging overhead. A red "FUD" virus has taken over the crew's suits and turned them into armoured troopers. Fight through the station's halls, labs, hangar and greenhouse, use your blasters and blade, and fly a fighter out of the hangar bay.

Built with [three.js](https://threejs.org) r147. Works on computers and phones.

## Play it

The game is one HTML page plus an `assets/` folder. Browsers block loading the model files straight from disk, so serve the folder over HTTP:

```
git clone https://github.com/neshath/moonblade.git
cd moonblade
python3 -m http.server 8000
```

Then open http://localhost:8000 in Chrome, Edge, Firefox or Safari.

Any static host works the same way (GitHub Pages, Netlify, Cloudflare Pages), as long as `index.html` and `assets/` stay side by side.

It needs an internet connection the first time, because three.js and the fonts load from public CDNs (jsDelivr and Google Fonts).

## Controls

**Computer**

- **WASD:** move
- **Mouse:** aim, click to fire
- **Space:** jump, hold to fly
- **Shift:** dodge
- **Z:** crouch
- **C:** superspeed
- **V:** blade
- **H:** switch camera view
- **1 to 4:** pick a blaster
- **E:** use things, board the ship
- **G:** Ledger power
- **M:** map
- **T:** radio
- **Y:** low gravity

**Phone:** a left thumb stick moves you, and the buttons around the large Fire button cover the rest. The in-game "How to play" button lists everything.

## What's in the repo

- `index.html`: the whole game (code, styles, menus).
- `assets/*.z.json`: compressed 3D models (astronaut, trooper, X Bot rig), with plain `.json` copies as a fallback for browsers without `DecompressionStream`. Phones load the `_lite` versions.
- `assets/earth_*`: Earth day, night, cloud and water maps, as WebP (`_1k` versions for phones) with JPEG fallbacks.
- `assets/grate*`, `panel_n`, `solar`: station surface textures.
- `assets/ls1` to `ls6`: loading screen pictures.

Settings and progress are saved in the browser's local storage. A few shared features only work when the game runs inside Claude; outside it they are skipped.
