# Building from Source

## Requirements

- Xcode 16+
- macOS 13.0+ (deployment target)
- Homebrew (for projectM dependency)

## Quick Build (Xcode)

```bash
open AudioBloom.xcodeproj
# Select "AudioBloom" scheme → My Mac → ▶ Run
```

## CLI Build

```bash
xcodebuild -project AudioBloom.xcodeproj \
  -scheme AudioBloom \
  -configuration Release \
  -sdk macosx \
  CODE_SIGNING_ALLOWED=NO build
```

## projectM Dependency

The Milkdrop renderer requires libprojectM:

```bash
brew install projectm
```

## Packaging DMG

Use the included script:

```bash
zsh Scripts/package.sh
# Output: dist/AudioBloom-2.4.dmg
```

The script handles:
1. Clean Release build via `xcodebuild`
2. Embedding `libprojectM.3.dylib` into the app bundle
3. Bundling Milkdrop presets from Homebrew
4. Ad-hoc code signing with entitlements
5. DMG creation via `hdiutil`

For a Developer ID–signed build, export `AUDIOBLOOM_SIGN_ID` before running:

```bash
export AUDIOBLOOM_SIGN_ID="Developer ID Application: Your Name (TEAMID)"
zsh Scripts/package.sh
```

## Project Layout

```
AudioBloomApp/          macOS SwiftUI app (ContentView, NowPlayingBar, ChannelBrowserView…)
AudioBloomAudio/        DI.FM player, auth, channel model, API actor
AudioBloomPresets/      Milkdrop preset catalog
AudioBloomRendererGL/   projectM (Milkdrop) renderer host view
AudioBloomApp/AudioBloom/  Metal renderer + 12 visual presets
```

## Adding a Metal Preset

1. Add a new `case` to `AudioBloomPresetMode` in `AudioBloomRenderer.swift`
2. Add the `name` string for the new case
3. Implement the GPU code in `AudioBloomShaders.metal`:
   - `bgFrag` — background layer (case 12, 13, …)
   - `particleVert` — particle color/behavior
   - `auroraVert` — aurora-style trailing effect
4. Optionally update the AI preset routing in `ContentView.swift`
