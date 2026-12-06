# VanishCam for Noctalia v5

Noctalia v5 (`plugin_api = 43`) bar widget, quick-actions menu, and studio control panel for [VanishCam](https://github.com/Mhdomer/vanish_webcam).

## Features
- **Bar Widget:** Displays live camera status (`video-off`, `video`, `eye-off`, `snowflake`, `player-pause`) with a `1px` active status border, `secondary/0.18` vanished/frozen pill tint, optional mode label, middle-click quick Vanish/Reappear, and right-click quick actions menu.
- **VanishCam Studio Panel:**
  - Header with live status, collapsible Gesture Guide (`?`), Settings gear, and Start/Stop button.
  - Primary Vanish / Reappear / Start CTA and 2x3 quick toggles (`Freeze Frame`, `Blur Room`, `Ghost Echo`, `Pause Gestures`, `Show Preview`, `Mirror`) with soft alpha-tinted active states.
  - Live hot-swap 3x2 Effect Mode switcher (`Snap Void`, `Naruto Log`, `Dissolve`, `Particles`, `Itachi Crows`, `Goku Teleport`).
  - Snap Void Particle Excuse custom text input (22-char max), presets (`BRB...`, `GONE`, `AFK`, `MY INTERNET DIED`, `IN A MEETING`), and `Cycle Next (T)`.
  - Virtual Background selector (`Real Room`, `Studio`, `Minimal`, `Cyber`, `Browse` via `zenity`), `Load Saved Room (B)`, and `Recapture Room (7s)`.
- **Right-Click Quick Menu:** Compact popup with Start/Stop, Vanish/Reappear, Freeze, Pause Gestures, Show/Hide Preview, Recapture Room, and Plugin Settings.
- **Zero-Subprocess State Polling:** Reads `/tmp/vanish_cam.state.json` directly instead of spawning processes on every tick.
- **IPC Events:** Supports `toggle`, `action`, `freeze`, `blur`, `mirror`, `echo`, `pause`, `preview`, `mode`, and `bg`.

## Local Persistent Source Setup (Noctalia v5)
```bash
mkdir -p ~/.local/share/noctalia/dev-sources/vanish-cam-dev
ln -sfn /mnt/data/Projects/vanish_webcam/noctalia-v5 ~/.local/share/noctalia/dev-sources/vanish-cam-dev/vanish-cam
noctalia msg plugins source add vanish-cam-dev path ~/.local/share/noctalia/dev-sources/vanish-cam-dev
noctalia msg plugins enable mhdomer/vanish-cam
```
