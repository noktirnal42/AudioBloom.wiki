# Building from Source

## Requirements

- Xcode 16+
- macOS 13.0+

## Quick Build

```bash
open AudioBloom.xcodeproj
```

## CLI Build

```bash
xcodebuild -project AudioBloom.xcodeproj \
  -scheme AudioBloom \
  -configuration Release \
  -sdk macosx \
  CODE_SIGNING_ALLOWED=NO build
```

## Package a DMG

```bash
zsh Scripts/package.sh
```

Artifacts are written to:

```text
releases/<version>/AudioBloom-<version>.dmg
```

For Developer ID packaging:

```bash
export AUDIOBLOOM_SIGN_ID="Developer ID Application: Your Name (TEAMID)"
zsh Scripts/package.sh
```

## Project Layout

```text
AudioBloomApp/        macOS SwiftUI app, HUD, windows, settings, projector, camera
AudioBloomAudio/      Audio routing, capture, FFT, permissions, reactivity
AudioBloomPresets/    Milkdrop preset catalog, history, favorites, ratings, queueing
ThirdParty/           Renderer dependencies used for packaging
Scripts/              Release packaging scripts
docs/                 GitHub Pages content
```
