# Aurora Borealis — Filmic HDR ASCII Canvas 2D

A single-file generative ASCII painting that renders an animated **Aurora Borealis over Lofoten fjord peaks and a lit Nordic chalet** using nothing but plain JavaScript, HTML5 Canvas 2D, and opt-in procedural Web Audio—no external images, fonts, or libraries.

Inspired by terminal-styled creative coding reels, the scene builds progressively across 7 orchestrated steps while typing out syntax-highlighted JavaScript for each layer in real time.

## Features

- **Linear HDR Radiance & Filmic Tone Mapping**: `120 × 108` (`12,960`-cell) `Float32Array` radiance buffers with luminance-preserving soft-knee tone mapping (`L / (1 + L * 0.56)`) and a 3-tier cascading optical bloom pyramid.
- **4 Pleated Silk Aurora Curtains**: Continuous volumetric drapery folds with shimmering vertical pillars, sky-dome scatter, and interactive cursor ripples.
- **4 Live Aurora Palettes**: Switch cleanly between **Emerald**, **Storm**, **Glacier**, and **Solar Gold**, updating the sky, snow bounce lighting, progress hairline, and stage glow.
- **7-Step Animated Scene**:
  1. `sky()` — Polar cobalt twilight, FBM wind currents, and a diagonal Milky Way stardust arc.
  2. `stars()` — 140 twinkling stars (9 constellation hero halos), periodic meteors, and a sculpted crescent moon with lunar earthshine.
  3. `aurora()` — 4 pleated silk aurora curtains.
  4. `mountains()` — Asymmetric Lofoten mountain massifs with 2.5D granite facets, twin distant glacial spires, drifting valley mist, and distant fjord hamlet lights.
  5. `lake()` — Wide-angle compressed HDR fjord mirror with Fresnel sky sheen and 2 drifting glacial ice floes.
  6. `pines()` — 38 multi-depth snow-dusted conifers with aurora frost and warm firelight rim highlights.
  7. `cabin()` — Silhouetted reindeer stag on the left snowy bluff, snow-draped Nordic chalet with crisp window mullions, lit snow footpath, wooden dock, pier lantern, moored rowboat with mooring rope, crackling campfire with 18 rising embers, curling chimney smoke, and parallax snowfall.
- **Interactive Extras**: 3D mouse parallax, click-to-launch meteors with aurora surge waves, **Cinema Theater Mode**, PNG snapshot export, and an opt-in procedural Web Audio Nordic ambient soundscape.

## Controls

| Action | Button / Mouse | Keyboard |
| :--- | :--- | :--- |
| Play / Pause | `Pause` / `Play` | `Space` |
| Restart animation | `Replay` | `R` |
| Cycle aurora palette | `Emerald` / `Storm` / `Glacier` / `Solar Gold` | `P` |
| Toggle Web Audio soundscape | `Audio: Off` / `Audio: On` | `M` |
| Toggle Cinema Theater Mode | `Cinema` | `F` (`Esc` to exit) |
| Export PNG snapshot | `PNG` | `S` |
| Jump to layer `1–7` | Click the 7 progress squares | `1` – `7` |
| Ripple aurora / 3D parallax | Move pointer over canvas | — |
| Launch shooting star + surge | Click anywhere in the sky | — |

## Quick Start

Open `index.html` directly in any modern browser, or serve locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## GitHub Pages

Because the entire experience lives in `index.html` at the repository root with zero build steps or external assets, you can publish it directly via **Settings → Pages → Deploy from a branch (`main` / `/(root)`)**.

## License

[MIT](LICENSE)
