# Renderers and Presets

## Renderer Status

AudioBloom currently ships with two renderer families.

### Milkdrop / projectM

This is the reference renderer now. It supports:

- importable preset libraries
- ratings and favorites
- recent history
- queued-next presets
- traversal modes
- safer app-side transitions
- projector workflows
- Syphon publishing
- optional live camera texture layering
- Deck B A/B staging and app-managed compositing

### Metal

The Metal renderer remains available as an alternate built-in renderer and shader playground. It is no longer the primary product direction.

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
- Deck B staging, blend, swap, and app-managed compositing

Preset libraries live in:

```text
~/Library/Application Support/AudioBloom/Presets/
```

## Transitions

Native `projectM` second-preset worker transitions are disabled on macOS in the current runtime because they were unstable. AudioBloom uses a safer custom transition layer instead.
