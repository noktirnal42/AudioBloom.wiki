# Projector, Syphon, and Camera

## Projector Output

AudioBloom can route the visualizer to a second display while keeping controls available on the main screen.

This is useful for:

- TVs
- projectors
- stage displays
- external monitor performance setups

## Syphon

AudioBloom can publish the Milkdrop renderer over Syphon when `Syphon.framework` is installed on the Mac.

Current behavior:

- runtime detection only
- app launches fine without Syphon installed
- publishing is driven from the main Milkdrop renderer

## Live Camera Texture Layer

AudioBloom can capture a live camera feed and use it as a texture layer in the Milkdrop renderer.

Controls live in:

- `Settings > AI & Video`

You can toggle:

- camera capture foundation
- active camera device
- camera texture layer
- layer strength

## Experimental AI / ML Lab

The same `AI & Video` tab also includes early experimental toggles for:

- scene-aware transitions
- semantic preset steering
- camera vision analysis
- LLM mood prompting

These should be treated as experimental controls rather than finalized shipping automation.
