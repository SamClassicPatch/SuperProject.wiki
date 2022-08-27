A list of features included in this Serious Sam Classics patch. Features marked with `Steam` in the beginning exist in the official Steam patch. Some of these features can be toggled in the new menu under **Options** -> **EXE Patch Options** in-game.

# New features

### ----- Additions -----
- Modular user plugin system via custom dynamic link libraries.
  - Supported by the game, dedicated servers and engine tools (Editor, Modeler and SKA Studio).

### ----- Visuals -----
- `Steam` More screen resolutions. Includes 4:3, 16:9, 16:10 and 21:9 resolutions as well as other resolutions of similar formats in those lists, such as 5:4 (under 4:3) and 3:2 (under 16:10).
  - `Steam` Aspect ratio button, separating resolutions into different lists.
- Borderless window mode. "Fullscreen" switch has been replaced with the "Window Mode" that includes "Window", "Borderless" and "Fullscreen" options.
- `Steam` FOV patching based on aspect ratio.
  - Custom FOV commands (for first person & third person view) that work across all gamemodes. Limited to the 60-110 range.
  - Command for checking what FOV is currently set (`sam_bCheckFOV = 1;` while in-game).
- `Steam` Fixed mip distances on wider resolutions that caused things to disappear sooner on the same vertical FOV.
- `Steam` Weapon viewmodel FOV is now adjusted according to the aspect ratio.
- Reworked "Wide screen" functionality that fixes HUD display on wider resolutions (enabled by default).

### ----- User experience -----
- `Steam` Working server list via new query manager. Supports 3 different protocols: Legacy, DarkPlaces, GameAgent.
- Levels from other games on Serious Engine 1 (such as Nitro Family or Serious Sam Revolution) can now be safely stored in the game folder without crashing the game on start but they cannot be played.
- Separation of config options (such as `Game Options` or configs in `Advanced Options`) into groups under different option tabs for easier navigation.
- Game render in the menu background.
- `Steam` Serious Editor with support of 64-bit operating systems.

### ----- Other changes -----
- Removed "Waiting for server to continue" message from demos after changing levels.
- Menu elements now scale according to the window height instead of width (which previously made everything look too big with very little gaps).
- Up to 255 characters for editing player names and teams in-game.

# Differences with the Steam patch

**Advantages of the Steam patch:**
- QEffectsGL support

**Disadvantages of the Steam patch:**
- Lack of 21:9 and other resolutions.
- Only one master server protocol.
- Mip distance adjustments are broken.
- All of the new features are always on and cannot be toggled.
- No patched Serious Editor for The Second Encounter v1.05.