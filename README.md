# 3D Property

A scroll-driven, fully procedural Three.js architectural villa walkthrough with zero external 3D models, textures, or HDRIs required.

Live demo: coming soon

## What the scene includes

- **Two-storey modern villa**: Travertine ashlar piers and bronze-framed glazing on the ground floor, a cantilevered upper storey and dining wing with a timber slat screen, flat roofs with a solar array and planted roof-deck troughs, entry porch, and a terrace pergola draped in procedural bougainvillea.
- **Double-height interior**: Microcement floors, skylight light well, floating stone stair with glass balustrade and steel stringer, upper-floor gallery and glazed bedroom, living room with linen sofa and stone plinth table, dining room in the wing, flush oak doors, ceiling slot diffusers, and recessed HDR downlights.
- **Estate grounds & surroundings**: Infinity pool with tilework and a half-res planar Fresnel mirror, poolside teak loungers, wellness pavilion, cantilevered carport with SUV, stepping-stone garden paths, instanced lawn grass blades, palms and cypress, lit gate piers, and a surrounding neighbourhood skyline.
- **Procedural rendering & shaders**: Runtime canvas-generated textures and tangent-space normal maps, a procedural equirectangular sky and PMREM environment, GPU weathering noise (`onBeforeCompile`), wind vertex animation, additive dust motes, a frozen single-pass sun shadow map, and static geometry merged per material.
- **Adaptive performance**: Device-tier scaling for DPR, shadow maps, and foliage density, plus `prefers-reduced-motion` static camera stops.

## Quick start

No build step is required. Serve the directory with any static HTTP server:

```bash
npx serve
```

Or with Python:

```bash
python3 -m http.server 8000
```

Then open the local URL in your browser.

## Controls

- **Scroll**: Moves the camera along the walkthrough spline (street approach, entry portal, double-height interior, pool terrace, and aerial orbit).
- **Click & drag**: Subtle look-around offset from the current camera viewpoint (when `interactive: true`).

## Customisation

`scene.js` exports `createWalkthrough(container, options)`, which mounts the scene into any DOM element and returns a lifecycle handle (`progress`, `stop()`, `pause()`, `resume()`, `setOptions()`, `destroy()`). See `index.html` for the standalone scroll-track setup (`scrollTarget`, `scrollDriven`, `models: false`, and pinned `threeUrl`).

## Tech stack

- **3D**: Three.js r160 (loaded as an ES module via `threeUrl` in `index.html`)
- **Runtime**: Vanilla ES module JavaScript + WebGL / GLSL shaders (no bundler or external assets required)

## Licence

MIT — see [LICENSE](LICENSE). Third-party notices and fallback notes are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Created by [Monirul Polash](https://github.com/monirulpolash) — Shade Studio.
