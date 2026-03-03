# Changelog

## [2.4] — 2026-03-02

### Bug Fixes
- **Artwork loading** — Station and track artwork now reliably appears. Removed broken CDN URL fallback; added secondary API pass to patch artwork for all channels.
- **Skip track** — Skip button now correctly reconnects to the same station without doubling up streams. Processor is fully stopped before reconnect.
- **Hide control bar** — The chevron button now correctly collapses the now-playing bar (`hudPinned` → `hudVisible` binding fix).

### New Features
- **Like / Dislike songs** — 👍 / 👎 buttons in the now-playing control bar. Liked tracks saved across sessions. Dislike auto-skips to next song.
- **Liked Songs browser section** — The "Likes" tab now shows liked songs (not liked stations). Station favorites (★) remain in the Favorites tab.
- **Playlists section** — Shows your 30 most recently played stations.
- **Two new Metal presets:**
  - **Prism** (#10) — Hexagonal grid with per-cell hue rotation (ported from Flexi – Hexagon Grid)
  - **Disco** (#11) — Mirror ball with coloured light dots and floor reflection (ported from Martin – Disco Floor)

---

## [2.3] — 2026-02-15

- DI.FM channel artwork loading improvements
- Full DI.FM browser: Home, Radio Stations, Mix Shows, Favorites
- 5 new Metal presets: Plasma, Tunnel, Crystal, Ripple, Kaleidoscope

---

## [2.2.1]

- Fix: CFBundleShortVersionString was showing 2.0 in About dialog

## [2.2]

- Renderer sensitivity fixes
- AI Smart Preset — auto-selects Metal preset from audio energy profile
- Settings redesign with tabs
- SoundCloud stub (non-functional, reserved for future)

---

## [2.1.x]

Initial public releases. DI.FM streaming, Metal renderer with Nebula/Lava/Aurora/Neon/Vortex, projectM Milkdrop support, Projector Mode.
