> **Serious Sam Classics Patch** includes its own console commands for playing multiplayer games and running dedicated servers.

# Query manager
- `ms_strLegacyMS` - Master server IP to use for Legacy master server (`333networks.com` by default).
- `ms_strGameAgentMS` - Master server IP to use for GameAgent (`333networks.com` by default).
- `ms_strDarkPlacesMS` - Master server IP to use for DarkPlaces (`192.168.1.4` by default).
- `ms_bDebugOutput` - Display debug information while interacting with the master server (disabled by default).
- `ms_iProtocol` - Which master server protocol to use (`MS_LEGACY` by default).
  - `0` / `MS_LEGACY` - Legacy master server protocol (GameSpy replacement).
  - `1` / `MS_DARKPLACES` - DarkPlaces protocol.
  - `2` / `MS_GAMEAGENT` - GameAgent protocol (from SE1.10).
- `ms_bVanillaQuery` Keep using vanilla query manager but replace hardcoded GameSpy master server with Legacy master server (disabled by default).
> [!NOTE]
> This essentially returns master server functionality from the vanilla game but changes internal master server from `master.gamespy.com` to the value from `ms_strLegacyMS` command (only up to 18 characters). This might be more stable in certain cases compared to the patch's query manager but doesn't allow using master server protocols other than Legacy.

# Custom connection setting
These commands affect the configuration of the "Classics Patch preset" connection setting from the patch.

- `cli_bCustomPrediction` - Toggle prediction of movable entities; equivalent to vanilla `cli_bPrediction` (enabled by default).
- `cli_iCustomBufferActions` - Set amount of actions to buffer; equivalent to vanilla `cli_iBufferActions` (`2` by default).
- `cli_iCustomMinBPS` - Set minimum bytes per second that can be sent; equivalent to vanilla `cli_iMinBPS`. More = better (`50000`, i.e. 50 kB by default).
- `cli_iCustomMaxBPS` - Set maximum bytes per second that can be sent; equivalent to vanilla `cli_iMaxBPS`. More = better (`100000`, i.e. 100 kB by default).

# Anti-flood system
- `ser_bEnableAntiFlood` - Forbid clients from flooding the server with character change or chat message packets (enabled by default).
- `ser_iPacketFloodThreshold` - Maximum amount of packets a client may send per second before kicking them (`10` by default).
  - `0` - Client is kicked immediately after trying to send a chat message or change the character.
  - Below `0` - Don't check for packet flood.
- `ser_iMaxMessagesPerSecond` - Maximum amount of chat messages a client may send per second. If this amount is exceeded, the server issues a warning to the client (`2` by default).
  - `0` - Chat messages are disabled altogether.
  - Below `0` - No chat message limit per second.
- `ser_iMaxPlayersPerClient` - Forbid clients from joining the server if they exceed this amount of local players (`4` by default).
  - `1` - Clients cannot join in split-screen mode at all.

# Server options
- `ser_strAdminPassword` - Password for authorizing as a server administrator using the `!login` chat command. Leaving it blank prevents any non-server client from becoming an admin.
- `ser_strOperatorPassword` - Password for authorizing as a server operator using the `!login` chat command. Leaving it blank prevents any non-server client from becoming an operator.
- `ser_bMaskGUIDs` - Hide unique identifiers of player characters of other players from server clients to prevent them from being stolen (disabled by default).
> [!WARNING]
> This feature isn't the most efficient and may slow down the server by sending packets with a considerable delay under certain conditions.
> Due to engine limitations, if server saves a map with GUID masking on, reconnecting players will not be attached to their dummy player entities and will instead spawn as if they connected for the first time.
- `ser_bReportSyncBadToClients` - Notify clients about bad syncs whenever their game state doesn't sync with the server (disabled by default).
- `ser_bForbidVanilla` - Make the server exclusive to clients with the patch for better compatibility (disabled by default).
> [!NOTE]
> All clients should have the same version of the patch as the server in order to connect. If the client does not have the patch or has a different version of it, they will be prompted to download it.
- `ser_strCommandPrefix` - What prefix should chat commands start with. Can be multiple characters or none (`!` by default).

# Gameplay extensions
- `gex_bEnable` - Toggle usage of gameplay extensions. If disabled, sets all the settings underneath to vanilla-compatible values (enabled by default).
> [!WARNING]
> This setting makes the game incompatible with vanilla. Launched servers, saved games and recorded demos with this setting turned on cannot be played without the patch afterwards.

## Common extesions
- `gex_bFixTimers` - Fixes slowdown bug by adjusting logic timers of entities (enabled by default).
- `gex_fGravityAcc` - Multiply gravity acceleration on any level of any mod. Can be inverted by using negative values (`1.0` by default).

## Player extensions
- `gex_bUnlimitedAirControl` - Let players move around indefinitely while still in air, e.g. for easier platforming (disabled by default).
- `gex_fMoveSpeed` - Multiply player movement speed (`1.0` by default).
- `gex_fJumpHeight` - Multiply player jump height (`1.0` by default).

# Extension packets
These commands can be executed by the server (either via console or via a dedicated server plugin) for sending special packets to clients to implement custom gamemodes or extend gameplay mechanics in any way.

All commands that start with `pck_Entity` always take entity ID as the first argument, unless it's not an `INDEX` argument.

## Event setup
- `pck_SetupEvent(INDEX)` - Start setting up an event under a specific identifier (see below).
- `pck_EventFieldIndex(INDEX, INDEX)` - Set event property under an index to some integer.
- `pck_EventFieldFloat(INDEX, FLOAT)` - Set event property under an index to some real number.
- `pck_EventFieldVector(INDEX, FLOAT, FLOAT, FLOAT)` - Set three event properties starting from an index to three vector numbers.

### Avaialble event identifiers
These event identifiers match the ones from Serious Engine SDK. You can look up event fields by searching for `event <event name without EVENTCODE_>` within `.es` files of the `Entities` project.

```cpp
// Common events
EVENTCODE_EStop
EVENTCODE_EStart
EVENTCODE_EActivate
EVENTCODE_EDeactivate
EVENTCODE_EEnvironmentStart
EVENTCODE_EEnvironmentStop
EVENTCODE_EEnd
EVENTCODE_ETrigger
EVENTCODE_ETeleportMovingBrush
EVENTCODE_EReminder
EVENTCODE_EStartAttack
EVENTCODE_EStopAttack
EVENTCODE_EStopBlindness
EVENTCODE_EStopDeafness
EVENTCODE_EReceiveScore
EVENTCODE_EKilledEnemy
EVENTCODE_ESecretFound

// Specific events for the player
EVENTCODE_ESound
EVENTCODE_EScroll
EVENTCODE_ETextFX
EVENTCODE_EHudPicFX
EVENTCODE_ECredits
EVENTCODE_ECenterMessage
EVENTCODE_EComputerMessage
EVENTCODE_EVoiceMessage
EVENTCODE_EHitBySpaceShipBeam

// Events for item receival
EVENTCODE_EAmmoItem
EVENTCODE_EAmmoPackItem
EVENTCODE_EArmor
EVENTCODE_EHealth
EVENTCODE_EKey
EVENTCODE_EMessageItem
EVENTCODE_EPowerUp
EVENTCODE_EWeaponItem

// Specific entity events
EVENTCODE_ERestartAttack
EVENTCODE_EReconsiderBehavior
EVENTCODE_EForceWound
EVENTCODE_ESelectWeapon
EVENTCODE_EBoringWeapon
EVENTCODE_EFireWeapon
EVENTCODE_EReleaseWeapon
EVENTCODE_EReloadWeapon
EVENTCODE_EWeaponChanged

// Initialization events
EVENTCODE_EAirShockwave
EVENTCODE_EAirWave
EVENTCODE_ESpawnEffect
EVENTCODE_ESpawnSpray
EVENTCODE_EBulletInit
EVENTCODE_ELaunchCannonBall
EVENTCODE_ECyborgBike
EVENTCODE_ESpawnDebris
EVENTCODE_EDevilProjectile
EVENTCODE_ESpawnEffector
EVENTCODE_EFlame
EVENTCODE_ELaunchLarvaOffspring
EVENTCODE_EAnimatorInit
EVENTCODE_EViewInit
EVENTCODE_EWeaponsInit
EVENTCODE_EWeaponEffectInit
EVENTCODE_ELaunchProjectile
EVENTCODE_EReminderInit
EVENTCODE_ESeriousBomb
EVENTCODE_ESpawnerProjectile
EVENTCODE_ESpinnerInit
EVENTCODE_ETwister
EVENTCODE_EWatcherInit
EVENTCODE_EWater
```

## Entity instantiation
- `pck_EntityCreate(CTString)` - Create a new entity using a class link filename from the `Classes` folder (e.g. `"Boneman"` to create a Kleer skeleton).
- `pck_EntityDelete(INDEX, INDEX)` - Delete an entity from the world. Second argument determines whether or not to delete **all** entities of the same class type.
- `pck_EntityCopy(INDEX, INDEX)` - Copy an entity at the same place a number of times (from `0` to `31`).

## Entity logic
- `pck_EntityEvent(INDEX)` - Send [previously set up event](#Event-setup) to an entity.
- `pck_EntityItem(INDEX)` - Receive item by an entity via a [previously set up event](#Event-setup).
- `pck_EntityInit(INDEX)` - Initialize a freshly created entity (or reinitialize it).
- `pck_EntityInitEvent(INDEX)` - Initialize a freshly created entity (or reinitialize it) with a [previously set up event](#Event-setup).

## Entity placement
- `pck_EntitySetPos(INDEX, FLOAT, FLOAT, FLOAT, INDEX)` - Set new position to an entity (X, Y, Z). Last argument determines whether or not to set a relative position (add to the current one).
- `pck_EntitySetRot(INDEX, FLOAT, FLOAT, FLOAT, INDEX)` - Set new rotation to an entity (H, P, B). Last argument determines whether or not to set a relative rotation (add to the current one).
- `pck_EntityTeleport(INDEX, FLOAT, FLOAT, FLOAT, FLOAT, FLOAT, FLOAT, INDEX)` - Teleport an entity (X, Y, Z, H, P, B). Last argument determines whether or to teleport relative to the current position and orientation.

> [!NOTE]
> `pck_EntitySetPos()` sets relative position on the absolute grid, disregarding its orientation, while `pck_EntityTeleport()` takes orientation into consideration. For example, if the last created entity is rotated on its side, then `pck_EntityTeleport(0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1)` will move it horizontally by 1 meter, while `pck_EntitySetPos(0, 0.0, 1.0, 0.0, 1)` will move it slightly upwards.

## Entity properties
- `pck_EntityParent(INDEX, INDEX)` - Parent an entity to another entity (or clear the parent if it doesn't exist under some ID).
- `pck_EntityNumberProp(INDEX, CTString, INDEX, FLOAT)` - Set entity property under some name or ID to a number (integer, float, bool, color etc.). Relies on an index if the name is empty.
- `pck_EntityStringProp(INDEX, CTString, INDEX, CTString)` - Set entity property under some name or ID to a string. Relies on an index if the name is empty.
- `pck_EntityHealth(INDEX, FLOAT)` - Set entity health to a specific amount.

## Entity flags
- `pck_EntityFlags(INDEX, INDEX, INDEX)` - Set common flags as a mask to an entity. Last argument determines whether or not to remove the flags.
- `pck_EntityPhysicalFlags(INDEX, INDEX, INDEX)` - Set physical flags as a mask to an entity. Last argument determines whether or not to remove the flags.
- `pck_EntityCollisionFlags(INDEX, INDEX, INDEX)` - Set collision flags as a mask to an entity. Last argument determines whether or not to remove the flags.

### Available entity flags
```cpp
// Entity flags
ENF_SELECTED
ENF_ZONING
ENF_DELETED
ENF_ALIVE
ENF_INRENDERING
ENF_VALIDSHADINGINFO
ENF_SEETHROUGH
ENF_FOUNDINGRIDSEARCH
ENF_CLUSTERSHADOWS
ENF_BACKGROUND
ENF_ANCHORED
ENF_HASPARTICLES
ENF_INVISIBLE
ENF_DYNAMICSHADOWS
ENF_NOTIFYLEVELCHANGE
ENF_CROSSESLEVELS
ENF_PREDICTABLE
ENF_PREDICTOR
ENF_PREDICTED
ENF_WILLBEPREDICTED
ENF_TEMPPREDICTOR
ENF_HIDDEN
ENF_NOSHADINGINFO

// Entity physics flags
EPF_ORIENTEDBYGRAVITY
EPF_TRANSLATEDBYGRAVITY
EPF_PUSHABLE
EPF_STICKYFEET
EPF_RT_SYNCHRONIZED
EPF_ABSOLUTETRANSLATE
EPF_NOACCELERATION
EPF_HASLUNGS
EPF_HASGILLS
EPF_MOVABLE
EPF_NOIMPACT
EPF_NOIMPACTTHISTICK
EPF_CANFADESPINNING
EPF_ONSTEEPSLOPE
EPF_ORIENTINGTOGRAVITY
EPF_FLOATING
EPF_FORCEADDED
EPF_ONBLOCK_MASK
EPF_ONBLOCK_STOP
EPF_ONBLOCK_SLIDE
EPF_ONBLOCK_CLIMBORSLIDE
EPF_ONBLOCK_BOUNCE
EPF_ONBLOCK_PUSH
EPF_ONBLOCK_STOPEXACT
```

## Entity movement
- `pck_EntityMove(INDEX, FLOAT, FLOAT, FLOAT)` - Set new movement speed to a movable entity.
- `pck_EntityRotate(INDEX, FLOAT, FLOAT, FLOAT)` - Set new rotation speed to a movable entity.
- `pck_EntityImpulse(INDEX, FLOAT, FLOAT, FLOAT)` - Give impulse to a movable entity to launch it in some absolute direction.

## Entity damage
- `pck_SetupDamage(INDEX, INDEX, FLOAT)` - Begin setting up damage. First argument is an inflictor entity ID. Second argument is a damage type (from `DamageType` enum in SE1) and the last argument is damage amount.
- `pck_SetDirectDamage(INDEX, FLOAT, FLOAT, FLOAT, FLOAT, FLOAT, FLOAT)` - Setup direct damage. First argument is a target entity ID and the rest are two vectors: hit point and damage direction (hitX, hitY, hitZ, dirX, dirY, dirZ).
- `pck_SetRangeDamage(FLOAT, FLOAT, FLOAT, FLOAT, FLOAT)` - Setup damage in a radius. First three arguments define center position, while the last two arguments are fall-off and hot spot ranges.
- `pck_SetBoxDamage(FLOAT, FLOAT, FLOAT, FLOAT, FLOAT, FLOAT)` - Setup damage in a box area. Arguments are separated into min and max position vectors (X1, Y1, Z1, X2, Y2, Z2).
- `pck_EntityDamage()` - Send previously set up damage.
