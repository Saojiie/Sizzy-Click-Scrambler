# Sizzy-Click-Scrambler
# Sizzy

Plays randomized, noise-cleaned mouse click audio synced to your physical Left Mouse Button (Windows only).

## Setup

1. **Record your audio** (same mouse, mic position, and room — no heavy noise suppression):
   - `Clicks.mp3` *(required)* — 10–30 seconds of sustained LMB clicking, trimmed cleanly at the ends.
   - `Clickies.mp3` *(optional)* — 10–20 single LMB taps with ~0.3–0.5s of silence between each tap.

2. **Put the files in the same folder** as `sizzy.py` (or `Sizzy.exe`).

3. **Run Sizzy:**
   - **Python (3.9+):**
     ```bash
     pip install customtkinter numpy pygame pynput
     python sizzy.py
     ```
   - **Standalone `.exe`:** Double-click `Sizzy.exe`.

4. **Tune & save:** Adjust the volume, scramble, cutout, and peak-roll sliders, then click **Save Settings** (`sizzy_settings.json`). Audio automatically pauses while the Sizzy window is focused.

5. **Mix for recording:** Drop Sizzy to ~**75%** in Windows Volume Mixer (or capture it as a separate **Application Audio Capture** track in OBS), then click back into your game.

## Quick Fixes
- **Missing file popup:** Check that the file is named `Clicks.mp3` (not `Clicks.mp3.mp3`) and sits next to the script/`.exe`.
- **No sound in-game:** Run Sizzy as **Administrator** if your game runs as Administrator.
- **`0 single clicks` in header:** Re-record `Clickies.mp3` slightly louder with clear pauses between taps.
