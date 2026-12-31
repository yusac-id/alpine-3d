# Alpenblick — Alpine Valley

A single-file procedural Three.js r160 scene — no build step, no asset files, no textures. Everything in the scene is generated in code: terrain, water, village, vegetation, sky, and time-of-day blending.

## Run

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. An internet connection is required: Three.js and OrbitControls load from the jsDelivr CDN via an import map.

## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit |
| Scroll / pinch | Zoom |
| Right-drag / two-finger drag | Pan |
| `1`–`4` or the time pills | Dawn / Day / Sunset / Night (2.2s transitions) |
| View buttons or `V` | Cycle views: Overview → Village → Bridge → Lake → Summit |
| Auto Orbit button or `O` | Toggle auto-orbit; any drag or click on the scene cancels it |
| Sound button or `M` | Toggle procedural ambient nature sound (breeze, river, waterfall, birdsong) |
| Weather pills or `W` | Clear / Rain / Snow (smooth transitions; rain adds hiss to the ambience) |

## What's in the scene

- **Twin-summit ridged-noise massif** with distant ridge bands
- **Alpine lake** in a cirque, with a **waterfall** (plume mist) and a **glacial river** using a custom shader (flow noise, fresnel sky reflection, sun glints, bank foam, upstream rapids)
- **Village terrace**: 7 chalets, a church with tower/spire/clock, an arched wooden footbridge, gravel paths, a square with fountain, lamp posts, pasture fence, chimney smoke
- **Instanced vegetation**: ~950 pines, 90 broadleaf trees, 180 bushes, 170 boulders, 2200 grass tufts, 700 wildflowers
- **Atmosphere**: soft translucent drifting clouds (puffy cumulus, flat stratus banks, high feathery cirrus), circling birds, 900 stars, moon disc, motes/fireflies, and a procedural nature soundscape (breeze, river, waterfall rumble, birdsong) via the Sound button; occasional wind gusts sway the trees and grass, blow leaves across the valley and speed up the clouds; weather switches between clear, rain and snow
- **4-way time-of-day blending**

## URL parameters

| Param | Values | Effect |
| --- | --- | --- |
| `time` | `dawn` / `day` / `sunset` / `night` | Apply time of day instantly |
| `view` | `overview` / `village` / `bridge` / `lake` / `summit` | Jump to a camera view |
| `ui` | `0` | Hide the UI |
| `loader` | `0` | Skip the loading overlay |
| `cam` | `x,y,z,tx,ty,tz` | Custom camera position and target |
| `weather` | `clear` / `rain` / `snow` | Starting weather |

## Notes

- Deterministic static scene: seeded PRNGs generate the same terrain, village and vegetation on every load (gust timing, birdsong and the audio noise buffer use Math.random at runtime).
- WebGL2 is required; a fallback message is shown otherwise.
- Debug handle: `window.__alpine = { state, setTimeOfDay, renderer, scene, camera, controls, THREE }`.