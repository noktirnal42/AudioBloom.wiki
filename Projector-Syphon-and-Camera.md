# Projector, Syphon, and Camera

## Projector Output

AudioBloom can route the visualizer to a second display while keeping controls available on the main screen.

This is useful for:

- TVs
- projectors
- stage displays
- external monitor performance setups

## Syphon

AudioBloom bundles `Syphon.framework` and can publish Milkdrop frames without a separate user install.

Current behavior:

- Main workspace, Clean output, and Projector surfaces can be selected as the Syphon source
- app launches fine if Syphon publishing is disabled or unavailable
- publishing is tied to the Milkdrop / `projectM` renderer
- Mirror Main keeps Clean, Projector, and Syphon feeds aligned with the visible workspace frame

## Live Camera Texture Layer

AudioBloom can capture a live camera feed and use it as a texture layer in the Milkdrop renderer.

Controls live in:

- `Settings > Experimental`

You can toggle:

- camera capture foundation
- active camera device
- camera texture layer
- layer strength
- blend, mirror, flip, and rotation controls
- motion, edge, and silhouette vision masks

## Experimental AI / ML Lab

The same `Experimental` tab also includes early experimental toggles for:

- scene-aware transitions
- semantic preset steering
- camera vision analysis
- LLM mood prompting

These should be treated as experimental controls rather than finalized shipping automation.
