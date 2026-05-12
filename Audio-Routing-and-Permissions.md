# Audio Routing and Permissions

AudioBloom supports three source modes on macOS:

- `Microphone / Interface`
- `All App Audio`
- `Single App Audio`

## Microphone / Interface

Use this when you want to react to:

- a built-in microphone
- an external microphone
- an audio interface input

This mode requires **Microphone** permission.

## All App Audio

Use this when you want the visualizer to react to the full system playback mix.

This mode requires **Screen & System Audio Recording** permission because AudioBloom uses ScreenCaptureKit for app/system audio capture.

## Single App Audio

Use this when you want to capture one selected running app, such as:

- a browser
- Music
- another player app

This mode also requires **Screen & System Audio Recording** permission.

## Permission Troubleshooting

If AudioBloom shows `Needs permission` for app/system audio capture:

1. Open `Settings > Setup` or `Settings > Input`
2. Click `Request Screen & System Audio Recording Access` or `Open System Settings`
3. Grant access to AudioBloom
4. Relaunch the app if macOS asks you to

For the optional camera texture layer, grant **Camera** permission in `Settings > Experimental`.
