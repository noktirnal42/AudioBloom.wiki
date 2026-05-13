# Renderers and Presets

## Renderer Status

AudioBloom currently ships with two renderer families.

### Milkdrop / projectM

This is the reference renderer in v3.2.0. It supports:

- importable preset libraries
- ratings and favorites
- recent history
- queued-next presets
- traversal modes
- safer app-side transitions
- projector workflows
- Syphon publishing
- optional live camera texture layering
- Deck B A/B crossfading and app-managed compositing
- auto-advance timing surfaced in the Control Pane
- saved setlists and preset-assistant drafts

AudioBloom no longer ships the old Metal renderer path in the release build. Milkdrop / `projectM` is the product renderer.

## Milkdrop Preset Workflow

With the Milkdrop renderer active, AudioBloom supports:

- import `.milk` and `.prjm` files
- search by preset name or pack
- favorites
- ratings
- recent filter
- back / forward history
- queued-next preset behavior
- ordered, shuffled, favorites-only, and recent traversal modes
- Deck B independent navigation, per-deck gain, crossfader, blend mode, swap, and app-managed compositing

Preset libraries live in:

```text
~/Library/Application Support/AudioBloom/Presets/
```

## Transitions

Native `projectM` second-preset worker transitions are disabled on macOS in the current runtime because they were unstable. AudioBloom uses a safer custom transition layer instead.

Transition v2 includes Dissolve, Cinematic, Psychedelic, and Beat Punch styles. Scene-aware transition timing can consume local semantic cues without putting ML or analysis work in the renderer frame path.
