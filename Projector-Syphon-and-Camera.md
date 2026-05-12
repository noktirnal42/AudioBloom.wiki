# Projector, Syphon, and Camera

## Projector Output

AudioBloom can route the visualizer to a second display while keeping controls on the main screen. Use it for TVs, projectors, stage displays, or external monitor performance setups.

Recommended flow:

1. Keep the main AudioBloom workspace on your laptop screen.
2. Start audio capture and choose Milkdrop / `projectM`.
3. Use `Control Pane > Output > Projector` when a separate display is connected.
4. Stop projection from the Control Pane when the set is finished.

The projector surface is render-only. It does not include the control pane or preset browser.

## Clean Output

Clean output opens a separate render-only window that can be captured by OBS, AirPlay workflows, or window-capture tools. With mirroring enabled, Clean output receives the same composed frame as the main workspace.

## Syphon

AudioBloom bundles `Syphon.framework` and can publish Milkdrop frames without requiring users to install Syphon separately.

Available Syphon sources:

- `Main workspace`
- `Clean output window`
- `Projector`

Keep **Mirror Main to outputs** enabled for most live sets. It keeps Main, Clean, Projector, and Syphon visually matched during transitions, Deck B blends, and camera media-layer effects.

Performance notes:

- Start at 60 FPS for normal Syphon workflows.
- Lower Syphon to 30 FPS if the host VJ app or projector path stutters.
- Metal renderer mode does not publish Syphon frames.
- OBS Syphon input and external-display projector output were validated before the v3.1.0 release.

## Live Camera Texture Layer

AudioBloom can capture a live camera feed and use it as a texture layer in the Milkdrop renderer.

Controls include:

- camera capture
- active camera device
- texture layer on/off
- opacity
- blend mode
- mirror / flip / rotation
- optional motion, edge, and silhouette vision masks

Camera permission is only needed when the camera layer is enabled.

## Experimental AI / ML Lab

The same workflow area includes experimental toggles for:

- scene-aware transitions
- semantic preset steering
- camera vision analysis
- CoreML semantic training row logging
- manual semantic marker labels

These are lab controls. They are useful and local, but the trained CoreML model is not bundled as a default production classifier yet.
