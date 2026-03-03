# Metal Presets

AudioBloom includes 12 built-in Metal renderer presets — GPU-accelerated visualizers that react to the music in real time.

## Preset List

| # | Name | Style | Origin |
|---|---|---|---|
| 0 | Nebula | Deep space, blue/purple particles | Original |
| 1 | Lava | Volcanic heat, red/orange flow | Original |
| 2 | Aurora | Northern lights, green curtains | Original |
| 3 | Neon | Neon city, cyan/magenta grid | Original |
| 4 | Vortex | Rainbow spiral | Original |
| 5 | Plasma | Fluid sine-wave plasma | Flexi-inspired |
| 6 | Tunnel | Perspective tunnel dive | Original |
| 7 | Crystal | Voronoi faceted cells | Original |
| 8 | Ripple | Concentric interference rings | Original |
| 9 | Kaleidoscope | 6-fold symmetry fold patterns | Original |
| 10 | Prism | Hexagonal grid, per-cell hue rotation | Flexi – Hexagon Grid port |
| 11 | Disco | Mirror ball with coloured light dots | Martin – Disco Floor port |

## Switching Presets

- **Next Preset** — `]` key or Next Preset button in the toolbar
- **Previous Preset** — `[` key or Prev Preset button
- **AI Smart Preset** — Enable in Settings; automatically picks based on bass/mid/treble energy
- **Preset menu** — Click the preset name in the toolbar to jump to any preset

## Milkdrop / projectM Presets

In addition to Metal presets, AudioBloom supports the full [projectM](https://github.com/projectM-visualizer/projectm) engine for Milkdrop `.milk` preset files:

1. Open **Settings (⌘,)** → **Presets** tab
2. Click **Import Presets** to add `.milk` files
3. Switch to the **projectM** renderer via the renderer toggle
4. Use **Auto-advance** to cycle through presets automatically

## AI Smart Preset

When enabled, the AI picks from Metal presets based on audio analysis:

| Energy Profile | Preset |
|---|---|
| Heavy bass | Disco |
| Heavy groove (mid-heavy) | Lava |
| Crisp treble | Prism |
| Balanced mid | Aurora |
| Default | Nebula |

## Adding Custom Metal Presets

See [Building from Source](Building-from-Source) and the shader file `AudioBloomApp/AudioBloom/AudioBloomShaders.metal` — add a new `case` to `AudioBloomPresetMode` and implement it in the `bgFrag`, `particleVert`, and `auroraVert` functions.
