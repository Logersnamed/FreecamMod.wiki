# Weather & Time Control
Cycles weather and daytime state while active.

Keybind:
- `cycle_weather_time = F4`

Press once to start cycling, press again to stop.

# Teleport to Camera
Teleports player to current camera position.

Keybind:
- `teleport_to_camera = F3`

May cause your death, but who cares.

# Frame Stepper
Unfreezes game for a step amount of frames.

Config:

- `[frame_stepper].step`

Keybind:

- `step_frames = F2`

# Camera State Manager

Save, load, and interpolate between camera states (position, rotation, FOV).

Config:

- `[camera_state_manager].interpolation_time`

Keybinds:

- `Ctrl + 0-9` → save state
- `0-9` → load state

To interpolate, press number keys in the order you want them to load. Interpolation starts when all number keys are released.

Note: keybinds are hardcoded and not configurable.

# Path Recorder

Records full camera movement and plays it back exactly.

Keybinds:

- `start/end_recording = F8`
- `start/end_playing_recording = F9`

Press F8 to start recording. Move your camera however you like.  
Press F8 again to stop recording.  
To play back the recording, press F9 (if still recording, F9 will end recording automatically).  
To stop playback, either press F9 again or simply wait for it to finish.  

# Speedhack
Controls game speed.  
Use fps unlocker for lower speeds.

Keybinds:
- `scroll_speedhack_modifier = V`
- `toggle_speedhack = F7`
- `reset_speedhack_speed = CTRL + V + R !CTRL`

Press F7 to toggle speedhack  
Holding V, use scroll wheel to change speed  
Press Ctrl + V + R to reset speed to 1.0
