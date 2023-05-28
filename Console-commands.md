> **Serious Sam Classics Patch** includes a lot of its own commands for manipulating new features or just disabling them.

# Global commands
These commands are accessible across almost every patch module, if supported.

## Functions
- `PatchInfo()` - Display information about the patch. Includes release version number.
- `ListPlugins()` - Display all currently loaded plugin modules.
- `EnablePlugin(INDEX)` - Enable plugin under some index.
  - Example: `EnablePlugin(0)` - Enables under the first index.
- `DisablePlugin(INDEX)` - Disable plugin under some index.
  - Example: `DisablePlugin(0)` - Disables plugin under the first index.

## Commands

### Common options
- `sam_bPatchVersionLabel` - Toggle patch version label in the bottom right corner of the main menu (enabled by default).
- `sam_strTFEDir` - Full path to the directory with The First Encounter installation (automatically set to the neighboring Steam folder, i.e. `..\Serious Sam Classic The First Encounter\`) **[Only for TSE]**.
- `sam_bBackgroundGameRender` - Keep rendering the game while in menu instead of the menu background (enabled by default).
- `sam_bAdjustForAspectRatio` - Set screen's wide adjustment according to the aspect ratio of the game window; fixes HUD display on wide resolutions (enabled by default; replaces `sam_bWideScreen`).
- `sam_bOptionTabs` - Toggle config option separation by tabs on the left (enabled by default).
- `sam_bDecoratedServerNames` - Toggle text decorations (e.g. color tags) in server names in the server list (enabled by default).

### FOV options
- `sam_bUseVerticalFOV` - Adjust player view FOV according to the aspect ratio of the game window (enabled by default).
  - Also adjusts mip distances and FOV of weapon viewmodels.
  - If set to `2`, it will only fix vertical FOV while viewing from the the player and not an external camera or any other entity.
- `sam_fCustomFOV` - Set custom FOV for the player view regardless of gamemode in the 60-110 range (`-1` by default).
- `sam_fThirdPersonFOV` - Set custom FOV specifically for the player's third person view in the 60-110 range (`-1` by default).
- `sam_bCheckFOV` - Display currently set horizontal and vertical FOV during the game.

### Query manager
- `ms_strGameAgentMS` - Master server IP to use for GameAgent (`master.333network.com` by default).
- `ms_strLegacyMS` - Master server IP to use for Legacy master server (`master.333network.com` by default).
- `ms_strDarkPlacesMS` - Master server IP to use for DarkPlaces (`192.168.1.4` by default).
- `ms_bDebugOutput` - Display debug information while interacting with the master server (disabled by default).
- `ms_iProtocol` - Which master server protocol to use (`MS_LEGACY` by default).
  - `0` / `MS_LEGACY` - Legacy master server protocol (GameSpy replacement).
  - `1` / `MS_DARKPLACES` - DarkPlaces protocol.
  - `2` / `MS_GAMEAGENT` - GameAgent protocol (from SE1.10).

### Anti-flood system
- `ser_bEnableAntiFlood` - Forbid clients from flooding the server with character change or chat message packets (enabled by default).
- `ser_iPacketFloodThreshold` - Maximum amount of packets a client may send per second before kicking them (`10` by default).
  - `0` - Client is kicked immediately after trying to send a chat message or change the character.
  - Below `0` - Don't check for packet flood.
- `ser_iMaxMessagesPerSecond` - Maximum amount of chat messages a client may send per second. If this amount is exceeded, the server issues a warning to the client (`2` by default).
  - `0` - Chat messages are disabled altogether.
  - Below `0` - No chat message limit per second.
- `ser_iMaxPlayersPerClient` - Forbid clients from joining the server if they exceed this amount of local players (`4` by default).
  - `1` - Clients cannot join in split-screen mode at all.

### Server options
- `ser_strCommandPrefix` - What prefix should chat commands start with. Can be multiple characters or none (`!` by default).

### Other
- `sam_bReinitWorld` - Force reinitialization of logical entities upon loading the world (not multiplayer synchronized, unless all clients enable it!)

# Plugin commands
List of commands introduced by specific plugins included with the Serious Sam Classics patch.

## Accessibility
- `axs_bRedScreenOnDamage` - Toggle screen reddening upon taking damage (enabled by default).

## Advanced HUD

### Main commands
- `ahud_bEnable` - Toggle between vanilla HUD and the plugin HUD.
- `ahud_iTheme` - Customize HUD theme (`0` by default in TFE; `2` by default in TSE).
  - `0` - **The First Encounter** theme.
  - `1` - **Seriously Warped Deathmatch** theme.
  - `2` - **The Second Encounter** theme.
  - `3` - **Revolution** theme.
- `ahud_iScreenEdgeX` - Set offset from horizontal edges of the screen (`5` by default).
- `ahud_iScreenEdgeY` - Set offset from vertical edges of the screen (`5` by default).
- `ahud_fScopeAlpha` - Set opacity of the sniper scope in the 0-1 range (`1` by default) **[Only for TSE]**.
- `ahud_iShowPlayerPing` - Display ping of each player next to their stats in the player list (`0` by default).
  - `0` - Disabled.
  - `1` - Display ping in milliseconds.
  - `2` - Display ping as a signal strength.
- `ahud_bShowAmmoRow` - Toggle display of available ammo in the bottom right corner (enabled by default).
- `hud_bShowClock` - Reimplementation of a TSE command in TFE because the HUD supports it (disabled by default).
- `hud_bShowMatchInfo` - Reimplementation of a TSE command in TFE because the HUD supports it (enabled by default).

### HUD colorization
These commands can be used to customize HUD colors. They accept colors in the RGB format and can be specified as HEX values in the range `0x000000` - `0xFFFFFF` (no alpha channel).
- `ahud_bColorize` - Toggle custom colorization of the HUD (disabled by default).
- `ahud_iColorPreset` - Dummy command for updating color values using a script.
- `ahud_iColorBase` - Base color of the HUD, e.g. borders and player stats.
- `ahud_iColorIcon` - Color of normal icons, e.g. health, armor and weapon on screen.
- `ahud_iColorWeapon` - Color of weapon icons in the weapon selection list.
- `ahud_iColorSelect` - Color of a selected element, e.g. weapon in the selection list or ammo of the current weapon in the row.
- `ahud_iColorMax` - Color of the "over top" value, e.g. health above 100.
- `ahud_iColorTop` - Color of the "top" value, e.g. health in the 50-100 range.
- `ahud_iColorMid` - Color of the "middle" value, e.g. health in the 25-49 range.
- `ahud_iColorLow` - Color of the "low" value, e.g. health and ammo close to 0.

## Local Cheats
Keep in mind that these commands are **not** multiplayer synchronized, meaning that if you use them as a client, you will be kicked from the server due to desynchronizations with others. And if you use them as a server, it will desynchronize and kick all of the clients!

- `cht_WallWalking()` - Toggle wall walking for all local players.
- `cht_Noclip()` - Toggle noclip mode for all local players.
- `cht_SetHealth(INDEX)` - Set some health for all local players.
  - Example: `cht_SetHealth(1000)` - Sets 1000 health for all players.
- `cht_CreateWeapon(INDEX)` - Create `WeaponItem` of a specific type at all local players.
  - Example: `cht_CreateWeapon(4)` - Creates Tommygun weapon.
- `cht_CreateAmmo(INDEX)` - Create `AmmoItem` of a specific type at all local players.
  - Example: `cht_CreateAmmo(2)` - Creates Bullets ammo.
- `cht_CreateHealth(INDEX)` - Create `HealthItem` of a specific type at all local players.
  - Example: `cht_CreateHealth(0)` - Creates Pill health.
- `cht_CreateArmor(INDEX)` - Create `ArmorItem` of a specific type at all local players.
  - Example: `cht_CreateArmor(3)` - Creates Strong armor.
- `cht_CreatePowerUp(INDEX)` - Create `PowerUpItem` of a specific type at all local players.
  - Example: `cht_CreatePowerUp(4)` - Creates Serious Bomb power-up.
- `cht_iAutoKill` - Kill alive enemies every game tick. `0` - disabled; `1` - only enemies that can see you; `2` - all enemies.
- `cht_fAutoKillRange` - How close the enemies should be for the autokill cheat to affect them (`256.0` by default).

## Server Utilities
These commands are mostly usable while setting up a dedicated server via a config file, rather than the in-game console, so some of these commands won't appear in the console upon autocompletion (such as item type replacements).

### World settings
- `sutl_fStartHealth` - Set new starting health on all `PlayerStart` markers (`100.0` by default).
- `sutl_fStartArmor` - Set new starting armor on all `PlayerStart` markers (`0.0` by default).
- `sutl_fEnemyMultiplier` - Multiply amount of enemies from enemy spawners (`1.0` by default).
- `sutl_bMaxAmmo` - Give maximum amount of ammo on start (disabled by default).
- `sutl_iGiveWeapon<0 - 30>` - Give out (`1`) or take away (`0`) a specific weapon on start (`-1` - ignored by default).
- `sutl_iWeaponType<0 - 30>` - Replace specific weapon item type with another type or remove it using `-1` (`-100` - ignored by default).
- `sutl_iHealthType<0 - 14>` - Replace specific health item type with another type or remove it using `-1` (`-100` - ignored by default).
- `sutl_iArmorType<0 - 14>` - Replace specific armor item type with another type or remove it using `-1` (`-100` - ignored by default).
- `sutl_iPowerUpType<0 - 14>` - Replace specific power up item type with another type or remove it using `-1` (`-100` - ignored by default).
- `sutl_iReplaceWeapons` - Replace all weapon items (that haven't been specifically replaced) with a certain type (`-1` - ignored by default).
- `sutl_iReplaceHealth` - Replace all health items (that haven't been specifically replaced) with a certain type (`-1` - ignored by default).
- `sutl_iReplaceArmor` - Replace all armor items (that haven't been specifically replaced) with a certain type (`-1` - ignored by default).

### Sandbox commands (not multiplayer synchronized!)
These commands can be scheduled before the game starts (before loading in the world for dedicated servers) or executed during the game by the server client.

- `sutl_DeleteEntity(EntityID)` - Delete an entity under a specific ID.
- `sutl_InitEntity(EntityID)` - Inititalize/reinitialize an entity under a specific ID.
- `sutl_SetEntityPosition(EntityID, X, Y, Z)` - Move entity under a specific ID to a new position.
- `sutl_SetEntityRotation(EntityID, H, P, B)` - Rotate entity under a specific ID on its position (Heading, Pitch, Banking).
- `sutl_SetEntityProperty(EntityID, PropertyName, ValueAsString)` - Change property of an entity under a specific ID by its name.
  - Integer, boolean or type. For example: `"0"`.
  - Float number or range. For example: `"1.0"`.
  - String or path to a file. For example: `"Sounds\\Default.wav"`.
  - Entity ID for an entity pointer. For example: `"100"`.
  - 3D vector or angle. For example: `"180.0, 45.0, 0.0"`.
- `sutl_ParentEntity(EntityID, ParentID)` - Parent an entity under a specific ID to another entity by ID.

### Command scheduling
- `sutl_ListScheduledCommands()` - Show all sandbox commands that have been scheduled for the next server start.
- `sutl_ClearScheduledCommands()` - Clear all sandbox commands that have been scheduled for the next server start.

# Chat commands
These commands are available to server clients in-game and they rely on sending chat messages.

### Everyone
- `!map` - Displays name of the current level and its world file.

### Admin-only
- `!log` - Displays log of all clients by their client identity index that have ever joined the server. These indices are used in other commands.
- `!ban <index> [time]` - Ban all clients under some identity index for a specific amount of time. Time to less than `0` sets an indefinite time.
  - Example: `!ban 1 3600` - Bans all clients under the second identity index for 1 hour.
- `!mute <index> [time]` - Mute all clients under some identity index for a specific amount of time. Time to less than `0` sets an indefinite time.
  - Example: `!mute 2` - Mutes clients under the third identity index for 5 minutes.
- `!kick <index> [reason]` - Kick all clients under some identity index with an optional reason.
  - Example: `!kick 1 You are a headless freak!` - Kicks all clients under the second identity index with a reason.

# Hidden commands
These commands are not marked with a "user" flag, meaning that autocompletion will not work on them and they won't be publicly listed. To call them, you have to type them in full on your own.

The reason why they're hidden is so normal users don't accidentally call them because their function is very specific and they are present mostly for debugging purposes.

- `SaveTFEDirectory(INDEX)` - Save TFE directory from `sam_strTFEDir` into `Data/Var/TFE_Dir.var`. (`INDEX` is a dummy integer argument) **[Only for TSE]**.
- `ListPatches()` - Display all available function patches under their respective indices.
- `EnablePatch(INDEX)` - Set function patch under some index.
  - Example: `EnablePatch(0)` - Sets patch under the first index.
- `DisablePatch(INDEX)` - Remove function patch under some index.
  - Example: `DisablePatch(0)` - Removes patch under the first index.
- `GetFuncPatch(CTString)` - Retrieves index of a function patch by its assigned name for use in `EnablePatch()` and `DisablePatch()`.
  - Example: `DisablePatch(GetFuncPatch("CDrawPort::BlendScreen()"))` - Disables patch that controls red screen on damage.