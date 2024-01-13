> **Serious Sam Classics Patch** includes its own console commands for manipulating or toggling new features.

# Game options
- `sam_bPatchVersionLabel` - Toggle patch version label in the bottom right corner of the main menu (enabled by default).
- `sam_bNotifyAboutUpdates` - Toggle notifications about new patch versions upon starting the game (enabled by default).
- `sam_bBackgroundGameRender` - Keep rendering the game while in menu instead of the menu background (enabled by default).
- `sam_bAdjustForAspectRatio` - Set screen's wide adjustment according to the aspect ratio of the game window; fixes HUD display on wide resolutions (enabled by default; replaces `sam_bWideScreen`).
- `sam_bOptionTabs` - Toggle config option separation by tabs on the left (enabled by default).
- `sam_bLevelCategories` - Toggle selection of a level category before selecting a level to play (enabled by default).
- `sam_bLevelFiltering` - Toggle level filtering options in the level selection menu for easier navigation (enabled by default).
- `sam_bDecoratedServerNames` - Toggle text decorations (e.g. color tags) in server names in the server list (enabled by default).

# Gameplay options
- `sam_bUseVerticalFOV` - Adjust player view FOV according to the aspect ratio of the game window (enabled by default).
  - Also adjusts mip distances and FOV of weapon viewmodels.
  - If set to `2`, it will only fix vertical FOV while viewing from the the player and not an external camera or any other entity.
- `sam_fCustomFOV` - Set custom FOV for the player view regardless of gamemode in the 60-110 range (`-1` by default).
- `sam_fThirdPersonFOV` - Set custom FOV specifically for the player's third person view in the 60-110 range (`-1` by default).
- `sam_bCheckFOV` - Display currently set horizontal and vertical FOV during the game.
- `gam_bAutoUpdateShadows` - Automatically update shadow maps upon loading into games or playing demos (enabled by default).

# Other commands
These commands are usually used in combination with other commands and/or features.

- `sam_bReinitWorld` - Force reinitialization of logical entities upon loading the world (not multiplayer synchronized, unless all clients enable it!)
- `cmd_iGoToMarker` - PlayerMarker to teleport the player to after loading a map using `StartMap()` (`0` by default).
- `cmd_bServer` - Starts a multiplayer game after loading a map using `StartMap()` (`0` by default).
- `inp_afAxisValues[AXIS_CT]` - Array of constants that contains values of current input axes in-game. Takes an index from `0` to `AXIS_CT - 1`, or optionally one of the constants (engine-defined):
  - `0` / `AXIS_NONE` - Very first axis. Should always be set to `0.0` and is used as a dummy axis.
  - `1` / `AXIS_M1_X` - Horizontal mouse movement.
  - `2` / `AXIS_M1_Y` - Vertical mouse movement.
  - `3` / `AXIS_M1_Z` - Scroll wheel power that reaches `0.0` over time. Scrolling up adds a number; scrolling down subtracts it.
  - `4` / `AXIS_M2_X` - Horizontal movement of the "second mouse".
  - `5` / `AXIS_M2_Y` - Vertical movement of the "second mouse".
  - `8` / `AXIS_JOY_CT` - Maximum amount of joysticks (gamepads) supported by the engine.
  - `6` / `AXIS_PER_JOY` - Maximum axes per joystick (gamepad) supported by the engine. The axes are named XYZRUV.
  - `6` / `AXIS_JOY_1` - Very first axis of the very first joystick (defined as `1 + 3 + 2`, i.e. a "none" axis, the first mouse axes and the second mouse axes). Subsequent joysticks can be indexed by using a `AXIS_JOY_1 + AXIS_PER_JOY * n` formula, where `n` is an index of the joystick (from `0` to `AXIS_JOY_CT - 1`).
  - `54` / `AXIS_CT` - Maximum amount of input axes supported by the engine (the size of the array).

# Mod commands
These commands are only usable in a special mod that comes with a build for **The Second Encounter v1.07**. They can be used in the main game and are not exclusive to the mod itself (if custom mod isn't disabled).

- `gam_strClassicsPatchTheme` - Path to the game theme config that needs to be loaded (`Scripts\\ClassicsPatch\\Themes\\03_TSE.ini` by default).
- `con_tmConsoleFade` - Animation speed for opening and closing the console (`0.5` by default).
- `con_iBigFont` - Toggle bigger font in console that also scales with resolution (`0` by default).
  - `0` - Never big font.
  - `1` - Only for last lines (for better readability of chat messages).
  - `2` - Always on, including opened console.
- `gam_bShowPointerInBorderless` - Toggle display of game's mouse pointer in borderless window mode (enabled by default).
- `gam_bBigComputerFont` - Toggle bigger font in NETRICSA that also scales with resolution higher than 720p (enabled by default).
- `gam_bObserverViewOverlay` - Display observer view windows over the main view instead of to the side during the game (enabled by default).
- `gam_bObserverViewBackground` - Cover empty space under the observer view windows with a simple background, if `gam_bObserverViewOverlay` is disabled (enabled by default).
- `gam_fObserverViewSize` - Set the percentage of how much of the main screen will be used for observer view windows (`0.25` by default).
- `gam_bVerticalSplitScreen` - Place split-screen views side by side for two players on a single screen, e.g. 2 players on a normal resolution or 3-4 players in dualhead mode (disabled by default).
- `gam_iCustomBloodColor` - Custom client-side color for blood particles, stains and flesh (`0xFF0000FF` - red by default).
- `gam_iCustomBloodTheme` - Custom client-side theming for blood and gibs (`0` by default).
  - `0` - Automatically changes based on seasonal events; defaults to `1` otherwise.
  - `1` - Simple coloring using `gam_iCustomBloodColor`.
  - `2` - Forced color override using `gam_iCustomBloodColor`; uses brighter texture for the gibs.
  - `3` - Hippie mode with flowers and fruit from the vanilla game.
  - `4` - Party mode.
  - `5` - Christmas mode.
- `wpn_afViewPos[3]` - Weapon viewmodel position multiplication by XYZ axes (`1.0`, `1.0`, `1.0` by default).
- `wpn_afViewRot[3]` - Weapon viewmodel rotation multiplication by HPB angles (`1.0`, `1.0`, `1.0` by default).
- `wpn_fViewFOV` - Weapon viewmodel FOV multiplication (`1.0` by default).
- `wpn_bViewMirrored` - Weapon viewmodel mirroring, a.k.a. left-handed mode (disabled by default).
- `wpn_bPowerUpParticles` - Displays particles of active power-ups on the weapon viewmodel (disabled by default).
- `ResetWeaponPosition()` - Resets weapon viewmodel commands to default values.

## Controls
These optional arrays are used to add values to each controls axis for mimicking joysticks using keyboard keys, if needed. They take an index in a 0-2 range for XYZ axes or HPB angles.

- `ctl_afAddTranslation[3]` - Values to add to each translation axes per local player.
- `ctl_afAddRotation[3]` - Values to add to each rotation axes per local player.
- `ctl_afAddViewRotation[3]` - Values to add to each view rotation axes per local player.
