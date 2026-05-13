# Getting Started

## Requirements

- macOS 13.0 or later
- AudioBloom v3.2.0 DMG from GitHub Releases
- Microphone permission for mic/interface capture
- System Audio Recording permission for app/system audio capture
- Camera permission only if you enable the optional camera media layer

## Install

1. Download [AudioBloom-3.2.0.dmg](https://github.com/noktirnal42/AudioBloom/releases/download/v3.2.0/AudioBloom-3.2.0.dmg).
2. Open the DMG.
3. Drag `AudioBloom.app` into `/Applications`.
4. Launch AudioBloom from `/Applications`.

## First Run

AudioBloom opens a setup guide on new installs. Use it to:

- choose `Microphone / Interface`, `All App Audio`, or `Single App Audio`
- choose the matching microphone, system output, or running app from the second picker
- see the exact macOS permission required for that source
- start or restart capture
- stay on the recommended Milkdrop / `projectM` renderer

You can reopen the guide from `Settings > Setup`.

## First Visualizer Session

1. Start with `Microphone / Interface` if you want the fastest path to visuals.
2. Keep the renderer on Milkdrop / `projectM` for the richest workflow.
3. Import a preset pack or use the bundled presets.
4. Use the Control Pane for source gain, noise gate, beat sensitivity, preset navigation, auto-advance, Deck B, Syphon, and Projector controls.

## Common Permissions

- If microphone capture is silent, check `System Settings > Privacy & Security > Microphone`.
- If all-app or single-app audio is denied, check `System Settings > Privacy & Security > System Audio Recording`.
- If camera capture is denied, check `System Settings > Privacy & Security > Camera`.

Relaunch AudioBloom after changing System Audio Recording access if macOS requests it.
