# AudioBloom Wiki

AudioBloom is a native macOS audio visualizer focused on Milkdrop-style preset performance, app audio capture, optional camera textures, and live-output workflows.

## Start Here

- [Getting Started](Getting-Started)
- [Audio Routing and Permissions](Audio-Routing-and-Permissions)
- [Renderers and Presets](Renderers-and-Presets)
- [Projector, Syphon, and Camera](Projector-Syphon-and-Camera)
- [Building from Source](Building-from-Source)
- [Changelog](Changelog)

## Current Product Direction

AudioBloom is no longer documented as a DI.FM-first player app. The app has evolved into a dedicated visualizer with:

- Milkdrop / `projectM` as the reference renderer
- built-in Metal presets as a secondary alternate renderer
- audio routing for microphone, full system mix, or a single selected app
- preset import, search, favorites, ratings, history, queueing, and auto-advance
- Deck B A/B preset staging and app-managed compositing
- projector workflows, bundled Syphon publishing, and a live camera texture layer
- an experimental AI / ML lab in the `Experimental` settings tab

## Current Release

- [v3.0.9 on GitHub Releases](https://github.com/noktirnal42/AudioBloom/releases/tag/v3.0.9)
- [AudioBloom-3.0.9.dmg](https://github.com/noktirnal42/AudioBloom/releases/download/v3.0.9/AudioBloom-3.0.9.dmg)

v3.0.9 is the current hotfix release. It includes the installed-app permission/capture hardening from v3.0.8 plus a startup guard for empty projectM preset playlists.
