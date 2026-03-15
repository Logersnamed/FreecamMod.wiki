# Configuration

This page explains how to configure the mod using the `config.ini` file.
Default config can be found in [config/](https://github.com/Logersnamed/FreecamMod/blob/master/config/config.ini) directory.

> [!IMPORTANT] 
> If you changed something in the config while you are in game, don't forget to reload config with `reload_config` keybind.

# [keybinds]
Multiple keys can be combined using `+`  
Use `!` to specify restricted key that will prevent action if pressed. 

### Example:
```ini
action = CTRL + W                # action activates when control and W keys are both pressed.
action = LBUTTON + !ALT + D      # action activates when left mouse button and D key are both pressed and not ALT.
```

## Supported Keys

These names correspond to Windows **Virtual Key codes** internally.

**Letters:** A–Z  
**Numbers:** 0–9  
**Function Keys:** F1–F12  
**Numpad Keys:** NUM0–NUM9

## Mouse Buttons

| Key        | Description         |
| ---------- | ------------------- |
| `LBUTTON`  | Left mouse button   |
| `RBUTTON`  | Right mouse button  |
| `MBUTTON`  | Middle mouse button |
| `XBUTTON1` | Mouse side button 1 |
| `XBUTTON2` | Mouse side button 2 |

## Control Keys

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

## Navigation Keys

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

## System Keys

| Key           | Description  |
| ------------- | ------------ |
| `PRINTSCREEN` | Print Screen |
| `INSERT`      | Insert       |
| `DELETE`      | Delete       |

## Numpad Operations

| Key        | Description |
| ---------- | ----------- |
| `MULTIPLY` | Numpad *    |
| `ADD`      | Numpad +    |
| `SUBTRACT` | Numpad -    |
| `DECIMAL`  | Numpad .    |
| `DIVIDE`   | Numpad /    |

## Left / Right Modifier Keys

| Key      | Description   |
| -------- | ------------- |
| `LSHIFT` | Left Shift    |
| `RSHIFT` | Right Shift   |
| `LCTRL`  | Left Control  |
| `RCTRL`  | Right Control |
| `LALT`   | Left Alt      |
| `RALT`   | Right Alt     |

## Virtual Key Codes

You can also use raw **Windows Virtual Key codes**.  
Full list can be found here: https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes

### Example:

```ini
zoom_in = 0xBB      # Plus keycode
zoom_out = 0xBD     # Minus keycode
```

This allows binding keys that are not listed above.

