# ALPEN_PLAN — Realism Upgrade Plan for ALPENBLICK

Target: `/Users/oliver/Dev/opencode/alpine-mountain/index.html` — single-file Three.js r160 scene (baseline **3,768 lines**, currently verified: `node --check` OK, zero console errors).
Executor: local Qwen (`executor`). **Rules:** implement ONE task per session; edit only what the task names; preserve existing UI / camera modes / weather / time-of-day logic unless the task says otherwise; after editing run `node --check` on the extracted module script and take the listed screenshots; report changed anchors, parameters, and verification.

Screenshot recipe (headless Chrome, flags): `--headless=new --enable-logging=stderr --v=0 --hide-scrollbars --window-size=1440,900 --virtual-time-budget=18000 --use-angle=swiftshader --enable-unsafe-swiftshader --ignore-gpu-blocklist --screenshot=<abs path> "<url>"`, server `python3 -m http.server 8765 --directory /Users/oliver/Dev/opencode/alpine-mountain` (kill after). Output dir `/private/var/folders/0z/hqpsgk4d11l0w1jmlqnys5tm0000gn/T/opencode/alpine-shots/`. A healthy PNG is 0.4–1.5 MB (≈6 KB = blank page → real error, check logs for `uncaught|TypeError|ReferenceError|THREE.WebGLProgram`).

## Current state audit (already implemented — do NOT rebuild)
| Effect | Status in code |
|---|---|
| Mountain splatting (rock steep / snow gentle+high / grass / gravel / bed) | Done — terrain vertex colours incl. strata, fissure streaks, wet waterfall rock; 256² grain detail map `terrDetailTex` (repeat 64) |
| Rock normal detail / micro AO | Missing → **Task 1** |
| Valley grass variation & dirt / forest-floor patches | Partial (4 green tones + noise) → **Task 2** |
| Water: depth colour, fresnel, planar lake mirror, cube river env, foam lace/rills/rapids, ripple normals, transparent shallows, rain puddle/sky sheen | Done; residual: white rill/rapid streaks read as harsh white from overview distance → **Task 3** |
| Lighting: Sky addon, sun + PCFSoft shadows (2048), hemisphere, moon, ACES; low-res equirect env only for wet sheen | Partial → **Task 4** |
| Atmosphere: soft billboard clouds (cumulus/stratus/cirrus), FogExp2, stars, textured moon + halo, weather | Done; no sun glow → **Task 5** |
| Trees: InstancedMesh pines/broadleaf/bushes (scale/rotation/colour variation, sunk bases, wind sway + gust, snow caps) | Done; no contact shadows → **Task 6** |
| Village: PBR textures (stucco/planks/stone/shingles/cobble/gravel), night point + RectArea lights, wet gloss, snow slabs | Done |
| Post-processing (SMAA, bloom, grade, vignette) | Missing → **Task 7** |
| Performance: instancing, single merged terrain mesh, pixelRatio ≤ 2, shadow map 2048 | Done; audit → **Task 8** |

## Task 1 — Terrain rock normal map + roughness variation
Goal: micro-relief (normal detail) on rock/cliffs and varied roughness.
1. Right after `terrDetailTex` (terrain section) add:
   - `terrNormalTex`: 256² canvas RGB normal map from a seamless wrap-around value-noise height field (3–4 octaves): sample height at (x±e, y), (x, y±e) → tangent-space normal, encode `rgb = 128 + slope*strength`; `wrapS/T = RepeatWrapping`, `repeat.set(64, 64)`.
   - `terrRoughTex`: 256² grayscale canvas (values 205–255) from the same wrap noise; `repeat.set(64, 64)`.
2. Terrain `MeshStandardMaterial`: add `normalMap: terrNormalTex`, `normalScale: new THREE.Vector2(0.6, 0.6)`, `roughnessMap: terrRoughTex`; keep `roughness: 1` (effective 0.80–1.0). Do not change colours or vertex heights.
Acceptance: cliffs/slopes show fine rock relief in grazing light; no seams/black patches; all presets clean; node --check OK.
Shots: `v40-cliff` (`/?time=day&ui=0&cam=-2,54,-95,-12,40,-154`), `v40-day` (`/?loader=0`), `v40-sunset` (`/?time=sunset&ui=0`).

## Task 2 — Valley grass: forest-floor darkening + dirt patches
In the terrain vertex-colour loop (terrain section), after the `dry` / mottling lines and BEFORE the rock block:
- `const clump = fbm(x * 0.021 + 3.1, z * 0.021 - 7.4, 3) + fbm(x * 0.06 - 2.0, z * 0.06 + 5.0, 2) * 0.2;` (same noise as pine placement)
- `const forest = smoothstep(-0.05, 0.28, clump) * smoothstep(14, 26, rd);` → `col.lerp(C.grassDeep × 0.80, forest * 0.30)`
- `const dirt = smoothstep(0.62, 0.86, fbm(x * 0.045 - 3, z * 0.045 + 8, 3) * 0.5 + 0.5) * smoothstep(9, 18, rd);` → add `C.dirt = 0x8a7a58` to palette and `col.lerp(C.dirt, dirt * 0.6)`.
- Keep gravel/bed/river logic unchanged; never apply within 9 m of the river centre.
Acceptance: overview shows darker mossy patches where pine clumps sit, a few dry dirt patches; rock/snow unchanged.
Shots: `v41-day`, `v41-village` (`/?view=village&ui=0`), `v41-sunset`.

## Task 3 — Water: tame white streaks + deepen colour gradient
Only inside `WTR_FRAG` + the two `makeWaterMaterial` config lines:
- foam strengths: rill `0.55 → 0.36`; rapid `0.85 → 0.62`; lace `0.95 → 0.80`; final clamp `0.92 → 0.82`.
- thresholds: rill `smoothstep(0.60, 0.86, nS)` → `smoothstep(0.64, 0.90, nS)`; rapid `smoothstep(0.46, 0.68, …)` → `smoothstep(0.52, 0.74, …)`.
- foam tint: `vec3 foamCol = mix(uFoam, uShallow, 0.22);` use `foamCol` in `col = mix(col, foamCol, foam);`.
- depth: river `deep: 0x0b5d7a → 0x0a5673`; lake `sparkle: 0.85 → 0.70`; `base` start `uDeep` → `uDeep * 0.92`; shallows mix `shallowness * 0.8 → 0.9`.
Acceptance: river reads as a turquoise ribbon with delicate foam, no large white slabs from overview; rapids still white near falls; reflections intact.
Shots: `v42-river` (`/?time=day&ui=0&cam=44,36,92,14,17,38`), `v42-lake` (`/?time=day&ui=0&cam=-2,54,-95,-12,40,-154`), `v42-day`.

## Task 4 — IBL refinement (PMREM env for PBR/wet sheen) + softer shadows
- Weather section: after `wthEnvTex` creation add `const wthPmrem = new THREE.PMREMGenerator(renderer); const wthEnvPm = wthPmrem.fromEquirectangular(wthEnvTex).texture; wthPmrem.dispose();` and in the `wthWetSurfaces` loop assign `m.envMap = wthEnvPm;` (replacing `wthEnvTex`).
- `const envI = wet * (0.95 - 0.6 * nf);` → `wet * (1.15 - 0.72 * nf);`
- Shadow softness: after sun shadow setup add `sun.shadow.radius = 2.2;` (no other light changes; keep mapSize 2048, PCFSoft).
Acceptance: rain shots show richer reflections on wet roofs/plaza/terrain; shadows slightly softer; dry weather unchanged.
Shots: `v43-rain-village` (`/?weather=rain&ui=0&cam=31,35,72,52,23,47`), `v43-day`, `v43-night`.

## Task 5 — Atmosphere: soft sun glow (halo) + graded warm glow near horizon
- New small block in the ATMOSPHERE section (after the moon block; materials/objects named `atmSunGlow…`):
  - canvas 128² radial gradient (white core → warm tint → transparent), `SpriteMaterial({ map, transparent, opacity: 0, depthWrite: false, fog: false, blending: AdditiveBlending, color: 0xfff1d6 })`.
  - `THREE.Sprite`, scale ≈ (620, 620, 1), positioned each frame at `state.sunDir * 1450`.
  - opacity: `glow = smoothstep(0.02, 0.25, sunDir.y) * (0.25 + 0.75 * (1 - smoothstep(0.15, 0.55, sunDir.y))) * (1 - 0.85 * nightFactor)`.
  - skip god-ray cones unless trivially possible.
Acceptance: warm glow around low sun at dawn/sunset; hidden at night and when sun below horizon; day zenith unchanged.
Shots: `v44-sunset`, `v44-dawn` (`/?time=dawn&ui=0`), `v44-day`.

## Task 6 — Grounding: soft contact-shadow discs under trees & bushes
- New section appended before the last `</script>`: canvas 64² radial gradient (center black alpha 0.5 → 0 edge); `MeshBasicMaterial({ map, transparent: true, depthWrite: false, opacity: 0.5, color: 0x000000 })` hmm use white-on-alpha map with color 0x06140c; plane `PlaneGeometry(1, 1).rotateX(-Math.PI/2)`.
- Three `InstancedMesh`es reusing item arrays `vegPines` (radius factor 2.3), `vegLeafs` (2.6), `vegBushes` (1.2): position = (it.x, it.y + 0.24, it.z), scale (r*sx, 1, r*sz), no rotation; `renderOrder = 1`, `frustumCulled = false`, `castShadow = false`.
- Do not modify vegetation section itself.
Acceptance: soft dark pools at tree bases on grass; no hard squares or z-fighting; +3 draw calls.
Shots: `v45-village`, `v45-day`, `v45-rain`.

## Task 7 — Post-processing: EffectComposer (MSAA) + subtle bloom + grade/vignette + SMAA
- Add imports (after existing addon imports): `EffectComposer, RenderPass, UnrealBloomPass, ShaderPass, OutputPass` from `three/addons/postprocessing/…js` and `SMAAPass` from `three/addons/postprocessing/SMAAPass.js`.
- After renderer creation (or in a new post section placed AFTER the camera exists, before the loop — note loop is hoisted and now started with rAF so setup runs first): build
  `composer = new EffectComposer(renderer, new THREE.WebGLRenderTarget(w, h, { type: THREE.HalfFloatType, samples: 4 }))`; passes in order: `RenderPass(scene, camera)` → `UnrealBloomPass(Vector2(w,h), 0.22, 0.6, 0.82)` → `OutputPass()` → `ShaderPass(gradeShader)` → `SMAAPass(w, h)`.
- `gradeShader`: uniforms `tDiffuse, uVignette(0.28)`; fragment: radial vignette (smooth step), gentle contrast 1.04, split-tone: cool multiply (0.97, 0.99, 1.04) in shadows + warm (1.03, 1.0, 0.97) in highlights by luminance.
- Render loop: replace ONLY the final `renderer.render(scene, camera);` with `composer.render();` — keep `wtrRenderReflection()` / `wtrCaptureEnv()` (they call `renderer.render` directly) BEFORE it.
- Resize handler: `composer.setSize(w, h)`, `bloomPass.setSize(w, h)`, `smaaPass.setSize(w, h)`.
- Threshold 0.82 in linear HDR: only sun glints, emissive lamps/windows and brightest snow bloom.
Acceptance: image not washed out; AA preserved; lamps glow softly at night; glints sparkle; grade subtle; no console/shader errors.
Shots: `v46-day`, `v46-sunset` (`/?time=sunset&ui=0`), `v46-night-village` (`/?time=night&ui=0&cam=31,35,72,52,23,47`), `v46-rain` (`/?weather=rain&ui=0`).

## Task 8 — Performance & final QA
- Renderer options add `powerPreference: 'high-performance'` (keep antialias + pixelRatio ≤ 2).
- Ensure all resize paths (composer/bloom/smaa/reflection RT unchanged) work after window resize.
- Update README "What's in the scene" Atmosphere/Terrain bullets: rock normal detail + roughness variation, forest-floor & dirt splatting, PMREM wet sheen, sun glow, contact shadows, bloom + grade/vignette + SMAA post FX.
- Final sweep screenshots: day overview, village, lake, sunset, night, rain, snow; node --check; confirm zero console errors.

## Order of execution
Tasks 1 → 8, strictly one per executor session; Architect reviews the screenshots after each task before the next starts. Tasks 1–6 are independent; Task 7 after 6; Task 8 last.
