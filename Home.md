# Freecam Wiki
This page explains features, config, and keybinds.

# Features
## Weather & Time Control
Cycles weather and daytime state while active.

Keybind:
- `cycle_weather_time = F4`

Press once to start cycling, press again to stop.

## Teleport to Camera
Teleports player to current camera position.

Keybind:
- `teleport_to_camera = F3`

May cause your death, but who cares.

## Frame Stepper
Unfreezes game for a step amount of frames.

Config:

- `[frame_stepper].step`

Keybind:

- `step_frames = F2`

## Save / Load Camera State

Save and restore camera state (position, rotation, FOV).

Config:

- `interpolation_time`

Keybinds:

- `Ctrl + 0-9` → save state
- `0-9` → load state

To interpolate, press number keys in the order you want them to load. Interpolation starts when all number keys are released.

Note: keybinds are hardcoded and not configurable.

## Path Recorder

Records full camera movement and plays it back exactly.

Keybinds:

- `start/end_recording = F8`
- `start/end_playing_recording = F9`
- 
Press F8 to start recording. Move your camera however you like.
Press F8 again to stop recording.
To play back the recording, press F9 (if still recording, F9 will end recording automatically).
To stop playback, either press F9 again or simply wait for it to finish.
# Configuration

This page explains how to configure the mod using the `config.ini` file.
Default config can be found in [[config/](https://github.com/Logersnamed/FreecamMod/blob/master/config/config.ini)](https://github.com/Logersnamed/FreecamMod/blob/master/config/config.ini) directory.

## Freecam configuration

### [freecam]

| Parameter | Default | Description |
|----------|--------|------------|
| `hide_hud` | 1 | Hides in-game HUD automatically when enable freecam |
| `freeze_game` | 1 | Freezes almost entire game state |
| `freeze_entities` | 1 | Freezes entities except player |
| `freeze_player` | 1 | Freezes player. If disabled player will react on jump action |
| `disable_player_controls` | 1 | Disables input |
| `reset_camera_settings` | 1 | Reset camera pos/rotation/fov to default on enable |
| `always_use_custom_rotation` | 1 | Instead of using player camera as rotation source, uses a custom function. It allows more control over camera rotation. If always_use_custom_rotation = 0, some features won't work or may work incorrectly (e.g. freeze_game, roll rotation)

---

### [camera_settings]

| Parameter | Default | Description |
|----------|--------|------------|
| `sensitivity` | 1.0 | Mouse sensitivity |
| `default_speed` | 10.0 | Movement speed |
| `tilt_speed` | 0.5 | Roll speed |
| `speed_multiplier` | 2.5 | Speed boost |
| `zoom_speed` | 0.7 | Zoom speed |
| `min_fov_degrees` | 0.004985 | Min FOV |
| `max_fov_degrees` | 154.698593 | Max FOV |
| `pitch_limit_degrees` | 88.808456 | Camera limit on Y axis. Set 0 to remove limit. |

---

### [smooth_camera_settings]

| Parameter | Default | Description |
|----------|--------|------------|
| `smooth_camera_movement` | 1 | Camera won't stop instantly |
| `smooth_camera_rotation` | 0 | Cinematic camera rotation (like minecraft F8) |
| `sensitivity` | 0.5 | Sensitivity, while smooth_camera_rotation = 1 |
| `tilt_speed` | 0.05 | Tilt speed, while smooth_camera_rotation = 1 |

---


### [frame_stepper]

| Parameter | Default | Description |
|----------|--------|------------|
| `step` | 1 | Amount of frames to unfreeze for |

---


### [camera_state_manager]

| Parameter | Default | Description |
|----------|--------|------------|
| `interpolation_time` | 3.0 | Interpolation time (sec) |


# Keybinds configuration

## Syntax
Keys can be combined using `+`.
Use `!` to block a key condition.

Example:
```ini
action = CTRL + W
action = LBUTTON + !ALT + D
```

---

## Keybind List

### Core

|                |         |
| -------------- | ------- |
| Action         | Default |
| Toggle freecam | F1      |
| Reload config  | F5      |
| Reset settings | R       |
| Exit mod       | DELETE  |

---

### Camera Movement

|   |   |
|---|---|
|Action|Default|
|Forward|W|
|Backward|S|
|Left|A|
|Right|D|
|Up|SPACE|
|Down|SHIFT|
|Sprint|LBUTTON|
|Zoom in|0xBB|
|Zoom out|0xBD|
|Tilt left|Q|
|Tilt right|E|

---

### System

|   |   |
|---|---|
|Action|Default|
|Toggle freeze|P|
|Step frames|F2|
|Teleport to camera|F3|
|Weather/time cycle|F4|
|Record toggle|F8|
|Playback toggle|F9|

---

### Camera States

|            |            |
| ---------- | ---------- |
| Action     | Default    |
| Save state | CTRL + 0-9 |
| Load state | 0-9        |
## Supported Keys

These names correspond to Windows **Virtual Key codes** internally.

**Letters:** A–Z  
**Numbers:** 0–9  
**Function Keys:** F1–F12  
**Numpad Keys:** NUM0–NUM9

### Mouse Buttons

| Key        | Description         |
| ---------- | ------------------- |
| `LBUTTON`  | Left mouse button   |
| `RBUTTON`  | Right mouse button  |
| `MBUTTON`  | Middle mouse button |
| `XBUTTON1` | Mouse side button 1 |
| `XBUTTON2` | Mouse side button 2 |

### Control Keys

| Key         | Description        |
| ----------- | ------------------ |
| `BACKSPACE` | Backspace key      |
| `TAB`       | Tab key            |
| `ENTER`     | Enter / Return key |
| `SHIFT`     | Shift modifier     |
| `CTRL`      | Control modifier   |
| `ALT`       | Alt modifier       |
| `PAUSE`     | Pause / Break      |
| `CAPSLOCK`  | Caps Lock          |
| `ESC`       | Escape key         |
| `SPACE`     | Spacebar           |

### Navigation Keys

| Key        | Description |
| ---------- | ----------- |
| `PAGEUP`   | Page Up     |
| `PAGEDOWN` | Page Down   |
| `END`      | End         |
| `HOME`     | Home        |
| `LEFT`     | Left arrow  |
| `UP`       | Up arrow    |
| `RIGHT`    | Right arrow |
| `DOWN`     | Down arrow  |

### System Keys

| Key           | Description  |
| ------------- | ------------ |
| `PRINTSCREEN` | Print Screen |
| `INSERT`      | Insert       |
| `DELETE`      | Delete       |

### Numpad Operations

| Key        | Description |
| ---------- | ----------- |
| `MULTIPLY` | Numpad *    |
| `ADD`      | Numpad +    |
| `SUBTRACT` | Numpad -    |
| `DECIMAL`  | Numpad .    |
| `DIVIDE`   | Numpad /    |

### Left / Right Modifier Keys

| Key      | Description   |
| -------- | ------------- |
| `LSHIFT` | Left Shift    |
| `RSHIFT` | Right Shift   |
| `LCTRL`  | Left Control  |
| `RCTRL`  | Right Control |
| `LALT`   | Left Alt      |
| `RALT`   | Right Alt     |

### Virtual Key Codes

You can also use raw **Windows Virtual Key codes**.  
Full list can be found here: https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes

### Example:

```ini
zoom_in = 0xBB      # Plus keycode
zoom_out = 0xBD     # Minus keycode
```

This allows binding keys that are not listed above.