This page explains how to configure the mod using the `config.ini` file.
Default config can be found in [config/](https://github.com/Logersnamed/FreecamMod/blob/master/config/config.ini) directory.

# Freecam configuration

## [freecam]

| Parameter | Default | Description |
|----------|--------|------------|
| `freeze_game` | true | Freezes almost entire game state |
| `freeze_entities` | true | Freezes entities except player |
| `freeze_player` | true | Freezes player. If disabled player will react on jump action |
| `disable_player_controls` | true | Disables input |
| `reset_camera_state` | true | Reset camera pos/rotation/fov to default on enable |

---

## [game_options]
Controls in-game options. When Freecam is enabled, selected options are temporarily changed. When Freecam is disabled, original values are restored automatically.

| Parameter | Default | Description |
|----------|--------|------------|
| `hide_hud` | true | Hides in-game HUD |
| `disable_anti_aliasing` | false | Disables anti-aliasing |
| `disable_motion_blur` | false | Disables motion blur |

---

## [camera_settings]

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

## [smooth_camera_settings]

| Parameter | Default | Description |
|----------|--------|------------|
| `smooth_camera_movement` | true | Camera won't stop instantly |
| `smooth_camera_rotation` | false | Cinematic camera rotation (like minecraft F8) |
| `sensitivity` | 0.5 | Sensitivity, while smooth_camera_rotation = 1 |
| `tilt_speed` | 0.05 | Tilt speed, while smooth_camera_rotation = 1 |

---


## [frame_stepper]

| Parameter | Default | Description |
|----------|--------|------------|
| `step` | 1 | Amount of frames to unfreeze for |

---


## [camera_state_manager]

| Parameter | Default | Description |
|----------|--------|------------|
| `interpolation_time` | 3.0 | Interpolation time (sec) |


# Keybinds configuration

Gamepad keybinds are currently not configurable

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