# Changelog

## v3.2.0 — 2026-05-12

- finalized the source selector as source type plus target microphone, output, or running app
- switched app/system capture documentation to System Audio Recording through Core Audio process taps
- removed the screen-capture permission path for audio capture
- added Deck B independent navigation, per-deck pre-crossfader gain, blend mode, and true A/B crossfader controls
- moved auto-advance traversal controls into the Control Pane
- tightened the preset browser layout and playing-preset highlight behavior
- updated bundle identifiers and release packaging around `com.jeremymcvay.audiobloom`

## v3.1.0 — 2026-05-12

- promoted the completed Milkdrop performance shell into the public release line
- documented Deck B, media-layer, setup, setlist, and preset workflows as stable v3.1 workflows
- added the repeatable `./script/build_and_run.sh --soak` Milkdrop performance-soak path
- added Control Pane semantic training logging and marker controls
- added a repeatable `./script/build_and_run.sh --semantic-data` collection runner
- collected the first labeled CoreML semantic dataset and tuned the compact baseline trainer defaults
- refreshed README, GitHub Pages, and wiki branding around the current product

## v3.0.9 — 2026-05-12

- fixed a startup crash path when the projectM playlist is empty
- drew a safe idle OpenGL frame until presets are available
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
- added microphone/interface, all-app audio, and single-app audio routing
- added preset ratings, favorites, history, queueing, and traversal workflow improvements
- added optional Syphon publishing from the Milkdrop renderer
- added projector-focused HUD improvements and safer custom transitions
- added optional live camera texture layering in the Milkdrop renderer
- added experimental AI / ML controls

## Older Releases

See [GitHub Releases](https://github.com/noktirnal42/AudioBloom/releases) for packaged versions and tags.
