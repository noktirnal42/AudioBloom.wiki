# Getting Started

## Requirements

- macOS 13.0 or later
- Xcode 16+ (for building from source)

## Installation

### Download (Recommended)

1. Go to [Releases](https://github.com/noktirnal42/AudioBloom/releases)
2. Download the latest `AudioBloom-x.x.dmg`
3. Open the DMG and drag **AudioBloom** to your Applications folder
4. On first launch, right-click → **Open** to bypass Gatekeeper (ad-hoc signed build)

### Build from Source

```bash
open AudioBloom.xcodeproj
# Select "AudioBloom" scheme → My Mac → Build & Run
```

Or via CLI:

```bash
xcodebuild -project AudioBloom.xcodeproj \
  -scheme AudioBloom \
  -configuration Release \
  -sdk macosx \
  CODE_SIGNING_ALLOWED=NO build
```

## First Launch

1. AudioBloom opens with the visualizer and control bar
2. The DI.FM browser opens on the left — browse stations by genre
3. Click any station to start streaming
4. Free 96 kbps AAC streams work without an account

## Next Steps

- [Set up DI.FM premium](DI.FM-Setup) for high-quality streams
- [Explore Metal presets](Metal-Presets) for different visual styles
- [Learn keyboard shortcuts](Keyboard-Shortcuts)
