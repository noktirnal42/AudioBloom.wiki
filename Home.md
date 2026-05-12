# AudioBloom

**Milkdrop-first macOS visuals for live audio, projector workflows, Syphon publishing, Deck B staging, and CoreML-ready semantic controls.**

## Current Release

**AudioBloom v3.1.0** is the current public release.

- [Download AudioBloom-3.1.0.dmg](https://github.com/noktirnal42/AudioBloom/releases/download/v3.1.0/AudioBloom-3.1.0.dmg)
- [Verify AudioBloom-3.1.0.dmg.sha256](https://github.com/noktirnal42/AudioBloom/releases/download/v3.1.0/AudioBloom-3.1.0.dmg.sha256)
- [Project site](https://noktirnal42.github.io/AudioBloom/)
- [Release history](https://github.com/noktirnal42/AudioBloom/releases)

v3.1.0 promotes the stabilized Milkdrop shell, projector/Syphon workflows, Deck B compositor, setlists, camera media-layer controls, performance soak tooling, and first CoreML semantic-data pipeline into one coherent release.

## Start Here

- [Getting Started](Getting-Started)
- [Audio Routing and Permissions](Audio-Routing-and-Permissions)
- [Renderers and Presets](Renderers-and-Presets)
- [Projector, Syphon, and Camera](Projector-Syphon-and-Camera)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Building from Source](Building-from-Source)
- [Changelog](Changelog)

## What AudioBloom Does

| Workflow | Summary |
|---|---|
| Live audio input | Capture a microphone/interface, the full system mix, or one selected app. |
| Milkdrop presets | Import `.milk` and `.prjm` packs, search, rate, favorite, queue, and auto-advance. |
| Deck B staging | Blend or swap a staged second preset with app-managed compositing. |
| External output | Drive Clean output, projector surfaces, snapshots, and Syphon hosts. |
| Camera layer | Add optional camera texture layers with blend, mirror, rotation, and vision masks. |
| AI lab | Collect CoreML-ready semantic features, mark labels, train/evaluate candidate models. |

## Product Direction

AudioBloom is no longer documented as a DI.FM-first player app. It is a dedicated visualizer and performance-control shell with Milkdrop / `projectM` as the reference renderer. Built-in Metal presets remain available as an alternate renderer and shader playground, but the current product direction prioritizes preset workflow quality, output stability, and recoverable live-performance controls.
