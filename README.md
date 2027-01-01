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

- **Twin-summit ridged-noise massif** with distant ridge bands, slope/altitude splatting (rock strata + fissure streaks, snow, gravel), procedural grain detail + **normal and roughness maps**, and forest-floor darkening / dirt patches on the valley meadows
- **Alpine lake** in a cirque, with a **waterfall** (plume mist) and a **glacial river** using a custom shader (layered flow noise, ripple normals, depth-tinted turquoise water, fresnel **planar mirror reflection** for the lake and an environment-cube reflection for the river, sun sparkle, soft bank foam, upstream rapids)
- **Village terrace**: 7 chalets, a church with tower/spire/clock, an arched wooden footbridge, gravel paths, a square with fountain, lamp posts, pasture fence, chimney smoke
- **Instanced vegetation**: ~950 pines, 90 broadleaf trees, 180 bushes, 170 boulders, 2200 grass tufts, 700 wildflowers
- **Atmosphere**: soft translucent drifting clouds (puffy cumulus, flat stratus banks, high feathery cirrus), warm sun-glow halo at low sun, circling birds, 900 stars, textured moon + graded halo, motes/fireflies, and a procedural nature soundscape (breeze, river, waterfall rumble, birdsong) via the Sound button; occasional wind gusts sway the trees and grass, blow leaves across the valley and speed up the clouds; weather switches between clear, rain and snow (snow settles on roofs and trees, rain adds wet sheen, puddles and hiss)
- **Living valley**: grazing cows, a sheep flock, rabbits (hop bursts and rest), ducks on the lake, and soft contact-shadow discs grounding the trees and bushes
- **Lighting & post**: ACES tone mapping, PCF soft shadows, hemisphere + moon lights, warm night point lights and RectAreaLights in the village, PMREM-filtered wet-surface reflections; EffectComposer with subtle bloom, split-tone grade + vignette and SMAA antialiasing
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
- Debug handle: `window.__alpine = { state, setTimeOfDay, renderer, scene, camera, controls, THREE }`; post FX: `window.__alpenPost = { composer, bloom, grade, smaa, resize }`.
- Performance: instanced vegetation, single merged terrain mesh, pixel ratio capped at 2, 2048 shadow map, 1024×512 planar reflection target, HalfFloat MSAA composer target + SMAA.