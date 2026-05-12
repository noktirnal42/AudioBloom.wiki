# Changelog

## v3.0.9 — 2026-05-12

- fixed a startup crash path when the projectM playlist is empty
- draw a safe idle OpenGL frame until presets are available
- kept camera overlay, workspace mirror capture, and Syphon publishing alive during the idle frame
- extended local launch verification to catch delayed startup crashes before packaging

## v3.0.8 — 2026-05-10

- hardened installed-app permission and capture diagnostics for Microphone, Screen & System Audio Recording, and Camera
- improved ScreenCaptureKit audio sample handling
- suppressed stale replayd/ScreenCaptureKit stop callbacks during app teardown
- routed capture errors back to the main thread before publishing SwiftUI state

## v3.0.1 — 2026-05-06

- fixed a Screen & System Audio Recording permission regression affecting app/system audio capture
- stabilized the Milkdrop-first workflow after the `3.0.0` release

## v3.0.0 — 2026-05-06

- repositioned AudioBloom around the Milkdrop / `projectM` renderer as the primary path
- added richer audio routing: microphone/interface, all app audio, and single-app audio
- added preset ratings, favorites, history, queueing, and traversal workflow improvements
- added optional Syphon publishing from the Milkdrop renderer
- added projector-focused HUD improvements and safer custom transitions
- added optional live camera texture layering in the Milkdrop renderer
- added experimental AI / ML controls in the `AI & Video` tab

## Older Releases

See [GitHub Releases](https://github.com/noktirnal42/AudioBloom/releases) for earlier packaged versions and tags.
