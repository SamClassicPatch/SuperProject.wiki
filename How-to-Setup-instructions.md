> Various things you may want to set up before playing the game.

# Table of Contents

- [Installation](#installation)
- [Standalone binaries](#standalone-binaries)
- [Configuration file](#configuration-file)
  - [Config file rules](#config-file-rules)
  - [Global properties](#global-properties)
  - [The Second Encounter properties](#the-second-encounter-properties)
  - [Steam properties](#steam-properties)
- [Loading extra content](#loading-extra-content)
  - [Loading The First Encounter content](#loading-the-first-encounter-content)
  - [Loading Revolution content](#loading-revolution-content)
- [Custom level categories](#custom-level-categories)
- [Adding custom window resolutions](#adding-custom-window-resolutions)
- [Creating custom game themes](#creating-custom-game-themes)
- [Creating HUD color presets](#creating-hud-color-presets)
- [Adding custom poses and items for photo mode](#adding-custom-poses-and-items-for-photo-mode)

# Installation
Simple installation process. To ensure that you're installing a correct version of the patch for your game, remember that `TFE` and `TSE` stand for games (**The First Encounter** and **The Second Encounter** respectively), while `1.05` and `1.07` stand for engine versions.

1. Download desired version of the patch (`TFE1.05_<date>.zip` or `TSE1.07_<date>.zip` for Steam).
2. Navigate to the game folder and extract contents of the ZIP archive into it.
3. Agree to replace existing files (original game files, such as DLL files, are included with an `_OG` suffix at the end of their names).
4. `(Optional)` Download `SE1_RevResources.gro` and put it in the game folder if you intend on playing **Revolution** levels without mounting **Revolution** itself to **The Second Encounter**, which is a very rare and specific case.

# Standalone binaries
**Serious Sam Classics Patch** supports the ability to run the game from its own `Bin` folder to not interfere with vanilla libraries or possibly replace them. All you have to do is rename the `Bin` folder inside of the downloaded build and extract it into the game folder.

But, since this patch depends on the vanilla engine, you cannot immediately run any of the executables because some libraries are missing. You can simply copy them from the vanilla `Bin` directory into your own depending on the application you intend to run:
- All executables: `Engine.dll`, `mfc42.dll` and `MSVCRT.DLL`.
  - The first library is **Serious Engine** itself, while `mfc42.dll` provides graphical user interface for **Serious Editor** and `MSVCRT.DLL` makes all applications run on your system in the first place.
  - Note that `mfc42.dll` and `MSVCRT.DLL` libraries might already be installed on your machine from previous applications, including **Visual Studio**. In which case they aren't required to be in the same folder for the applications to run.
- `DedicatedServer_Custom.exe`: No extra libraries are needed to run the servers.
- `SeriousSam_Custom.exe`, `SeriousEditor_Custom.exe`: `ogg.dll`, `vorbis.dll` and `vorbisfile.dll`.
  - All of these libraries provide support for **OGG** music playback.

# Configuration file
**Serious Sam Classics Patch** includes features that can only be customized before launching the game. For that, you can create a special config file at `Data/ClassicsPatch/Config.ini` within the game directory and add properties to it that will be used upon starting any application.

These properties can also be customized in-game under **OPTIONS** -> **CLASSICS PATCH** -> **Config properties** and automatically resaved into the file upon applying to be used the next time the game starts.

## Config file rules
Rules of these config files are of a typical **INI** file. The specifics of this format are listed below.

- Key-value pairs are contained on single lines separated by an assignment operator, like this: `key = "value"`.
  - Quotes can only be optionally used on values, in case you need to append spaces on either end of the string, otherwise all whitespaces are stripped from both keys and values.
- If the assignment operator is missing or the line is otherwise invalid, it will be skipped.
- Key-value pairs can be separated into "sections" that are defined by a line enclosed in square brackets, like this: `[section]`.
  - If no section is specified before any key-value pairs, they're added into an "unnamed" section. `[]` section is equal to it.
- If it's a boolean switch, i.e. a value that can only be **true** or **false**, the values must meet the following criteria (case insensitive):
  - Strings starting with `t`, `y`, `1` or `on` are **true**.
  - Strings starting with `f`, `n`, `0` or `of` are **false**.
  - Any other string will be ignored and a hardcoded default value will be used.

## Global properties
These properties are set under an "unnamed" section and are usable in builds for any game.

| Key | Description | Example |
| --- | --- | --- |
| `CustomMod` | Overrides custom library loading. If not disabled, it will use `Entities`, `Game` and `GameGUI` libraries with a `_Custom` suffix in the base game and in mods without custom DLL files. | `CustomMod = 0` |
| `DebugPatcher` | Display actions of the function patcher in the log file (e.g. `SeriousSam_Custom.log`) for [debugging purposes](How-to-FAQ#the-game-displays-an-error-instead-of-starting). | `DebugPatcher = 1` |
| `DPIAware` | Can be used to disable DPI awareness of the game window, making it scale according to the Windows setting for a monitor. | `DPIAware = 0` |
| `ExtendedFileSystem` | Can be used to disable extensions to the file system, e.g. content loading from other directories. | `ExtendedFileSystem = 0` |
| `ExtendedInput` | Can be used to disable extensions to the input system, e.g. proper support of game controllers and Mouse Button 4 & 5. | `ExtendedInput = 0` |
| `ForceSeasonalEvent` | Forces a specific seasonal event based on the specified index. The value of `-1` lets the patch determine the current season automatically based on the current date. The value of `0` disables all seasonal events. | `ForceSeasonalEvent = 4` for the Christmas event |
| `FullAppIntegration` | Enables full integration of patch functionality into tool applications, i.e. file system extensions and 64-bit system support. Works with both vanilla tools and Steam-patched ones. | `FullAppIntegration = 1` |
| `NotifyAboutUpdates` | Toggles notifications about new patch versions upon starting the game. | `NotifyAboutUpdates = 0` |
| `MountSSRWorkshop` | Allows to load content from Steam workshop of **Serious Sam Classics: Revolution** using a path from `SSRWorkshop`. | `MountSSRWorkshop = 1` |
| `SSRWorkshop` | Specifies a path to Steam workshop of **Serious Sam Classics: Revolution** for loading its content. | `SSRWorkshop = "D:\SteamLibrary\steamapps\workshop\content\227780"` |

## The Second Encounter properties
These properties are set under an "unnamed" section and are only usable in builds for **The Second Encounter**.

| Key | Description | Example |
| --- | --- | --- |
| `MountTFE` | Allows to load content from **Serious Sam Classic: The First Encounter** using a path from `TFEDir`. | `MountTFE = 0` |
| `MountSSR` | Allows to load content from **Serious Sam Classics: Revolution** using a path from `SSRDir`. | `MountSSR = 1` |
| `TFEDir` | Specifies a path to **Serious Sam Classic: The First Encounter** for loading its content. | `TFEDir = "C:\SeriousSamTFE"` |
| `SSRDir` | Specifies a path to **Serious Sam Classics: Revolution** for loading its content. | `SSRDir = "D:\SteamLibrary\steamapps\common\Serious Sam Revolution"` |

## Steam properties
These properties are set under a `[Steam]` section.

| Key | Description | Example |
| --- | --- | --- |
| `Enable` | Establishes connection with your Steam client and notifies it that the game is running as if it was launched directly through Steam. If Steam isn't running or the game is unavailable (not owned), this feature is disabled. | `Enable = 0` |
| `ForServers` | Lets dedicated server application initialize and use Steam API, unless `Enable` is turned off. | `ForServers = 1` |
| `ForTools` | Lets Serious Editor and modeler applications initialize and use Steam API, unless `Enable` is turned off. | `ForTools = 1` |

# Loading extra content
To load extra content in your game, you can specify a list of relative and absolute paths on your hard drive with extra GRO files.

This feature is useful for when you have multiple instances of the game build but don't want to copy the same content across every game folder or when you want to organize the files instead of keeping everything in the root folder.

To do this, create a `Data/ContentDir.lst` text file within the game folder and add paths to it like this:
```
Content\
..\Storage\
D:\SeriousSamMaps\
```

- `Content\` - Loads GRO files from the 'Content' directory within the game folder.
- `..\Storage\` - Loads GRO files from a directory next to the game folder.
- `D:\SeriousSamMaps\` - Loads GRO files from a directory on some drive.

## Loading The First Encounter content
You can play **The First Encounter** content by mounting it to **The Second Encounter**.

1. Locate installation directory with **Serious Sam Classic: The First Encounter** and copy full path to it.
2. Open the aforementioned `Data/ClassicsPatch/Config.ini` and add a property to it like this: `TFEDir = "full path to TFE in quotes"`.

### Note
- If you have a localized version of **The First Encounter** and the content doesn't seem to be translated, try copying GRO packages with localization (e.g. `1_00_Texts_RUS.gro`) into **The Second Encounter** directory or any extra content directory.

## Loading Revolution content
You can play and use **Revolution** content (including from its workshop) by mounting it to **The Second Encounter**.

To mount the game:
1. Locate installation directory with **Serious Sam Classics: Revolution** and copy full path to it.
2. Open the aforementioned `Data/ClassicsPatch/Config.ini` and add a property to it like this: `SSRDir = "full path to SSR in quotes"`.

To mount workshop:
1. Locate Steam workshop directory with downloaded **Revolution** content. Relative to the Steam installation directory it should be at `(Steam)\steamapps\workshop\content\227780\`.
2. Open the aforementioned `Data/ClassicsPatch/Config.ini` and add a property to it like this: `SSRWorkshop = "full path to workshop in quotes"`.

### Note
- If you mount both **The First Encounter** and **Revolution**, the latter will take priority, replacing vanilla **The First Encounter** campaign with the one from **Revolution**.
- If you only mount **Revolution** game and leave `SSRWorkshop` property empty, it will automatically be set to `..\..\workshop\content\227780\` in order to load workshop content relative to the game folder (assuming the game is located inside the same Steam folder as workshop files).

# Custom level categories
You can create your own level categories to separate levels from one huge pile.

1. Create `Data/ClassicsPatch/LevelCategories` folder structure inside the game or the mod folder, if there isn't one already.
2. Create a new text file with a `.des` extension (e.g. `00_MyMaps.des`) and write your category name into it that will be displayed in-game (e.g. `MY COOL MAPS`).
  - You can also add optional description on the second line that will be displayed upon hovering over the category.
3. Create another text file with the same name but with a `.lst` extension (e.g. `00_MyMaps.lst`).
4. Open it with any text editor and fill it with a list of `.wld` files that the category should contain. For example:
```
Levels\MyMaps\Map01.wld
Levels\MyMaps\Map02.wld
Levels\MyMaps\Mappack_*.wld
Levels\Development\
```

### Note
- Level category lists support wildcards, e.g. `*` for matching any text and `?` for matching any character in the path to `.wld` files.
- To list all files under a specific directory, just specify the directory path (like the 4th line in the example).

# Adding custom window resolutions
You can create a list of custom resolutions for the game instead of manually typing them in inside the video options menu.

1. Create a `Data/ClassicsPatch/Resolutions.lst` text file (or copy one from the `SE1_ClassicsPatch.gro` archive).
2. Open it with any text editor and fill it with resolutions that you wish to use; one per line (e.g. `1440x720` or `1000x1000`).

### Note
- Resolutions are loaded in the exact same order they are listed in the file.
- If your native screen resolution isn't listed, it is automatically added at the end of the list by the game.

# Creating custom game themes
You can create your own themes in order to personalize the menu, the console and NETRICSA from the custom mod to your liking, which can then be selected from the in-game menu alongside the stock themes.

Any properties that are left unused in the theme config will be reset to the values used by **The Second Encounter** theme.

### Textures
Properties under the `[Textures]` section.

| Key | Purpose | Default value | Example |
| --- | ------- | ------------- | ------- |
| `BackTex`    | Texture of the main menu background. Stretched to fit the entire game window. | `"*"` (default TSE texture) | `BackTex = "Textures\MyMenuBackground.tex"` |
| `CloudsTex`  | Semi-transparent layer over the background texture that smoothly moves around. Can sometimes be doubled. | `"*"` (default TSE texture) | `CloudsTex = "Textures\MyClouds.tex"` |
| `GridTex`    | Layer that acts as a background texture for the console and NETRICSA. Usually looks like a grid. | `"*"` (default TSE texture) | `GridTex = "Textures\MyGrid.tex"` |
| `LogoTexA`   | Left part of the game logo in the main menu.  | `Textures\Logo\sam_menulogo256a.tex` | `LogoTexA = "Textures\MyGameLogoA.tex"` |
| `LogoTexB`   | Right part of the game logo in the main menu. | `Textures\Logo\sam_menulogo256b.tex` | `LogoTexB = "Textures\MyGameLogoB.tex"` |
| `PointerTex` | Mouse pointer texture visible in fullscreen or the borderless window mode. | `"*"` (default TSE texture) | `PointerTex = "Textures\MyMousePointer.tex"` |

### Flags
Properties under the `[Flags]` section.

| Key | Purpose | Default value | Example |
| --- | ------- | ------------- | ------- |
| `Column`       | Whether to display the TSE-esque column on the left side of the screen in the menu. | `true` | `Column = 0` |
| `Sam`          | Whether to display TSE-esque Sam to the right side from the center of the screen in the menu. | `true` | `Sam = 0` |
| `TFEClouds1`   | Whether to render the first layer of the cloud texture in the TFE style, rather than TSE. | `false` | `TFEClouds1 = 1` |
| `TFEClouds2`   | Whether to render the second layer of the cloud texture at all (like in TFE), which is typically only useful when there's no main menu background texture. | `false` | `TFEClouds2 = 1` |
| `TFEGrid`      | Whether to render the TFE-styled small grid in NETRICSA instead of a bigger TSE one. Also whether to render the same small grid in the console instead of none at all. | `false` | `TFEGrid = 1` |
| `ConClouds`    | Whether to render cloud texture layers in the console. Disabled for the Revolution theme. | `true` | `ConClouds = 0` |
| `CompRawColor` | Whether to use the raw color for borders in NETRICSA defined by the `Border` color instead of an average color between `BlueDark` and `Border` (like in TSE). Enabled for the Revolution theme. | `false` | `CompRawColor = 1` |

### Colors
Properties under the `[Colors]` section.

| Key | Purpose | Default value | Example |
| --- | ------- | ------------- | ------- |
| `OrangeLight`   | Highscore table header.                                                 | `0xFFD700` | `OrangeLight   = 0xFFFFFF` |
| `OrangeNeutral` | Various menu text/unselected menu elements.                             | `0xEE9C00` | `OrangeNeutral = 0xFFFFFF` |
| `OrangeDark`    | Unselected *disabled* menu element.                                     | `0x9B4B00` | `OrangeDark    = 0xFFFFFF` |
| `OrangeDarkLT`  | Selected *disabled* menu element.                                       | `0xBC6A00` | `OrangeDarkLT  = 0xFFFFFF` |
| `BlueDarkHV`    | Net graph background.                                                   | `0x151C23` | `BlueDarkHV    = 0xFFFFFF` |
| `BlueDark`      | Various background elements, including dummy background color.          | `0x2A3846` | `BlueDark      = 0xFFFFFF` |
| `BlueDarkLT`    | Background of currently edited textboxes.                               | `0x43596F` | `BlueDarkLT    = 0xFFFFFF` |
| `BlueNeutral`   | Main menu borders and background elements (Sam, column, grid textures). | `0x5C7A99` | `BlueNeutral   = 0xFFFFFF` |
| `BlueLight`     | Loading bar with several levels of tint.                                | `0x64B4FF` | `BlueLight     = 0xFFFFFF` |
| `BlueGreenLT`   | Center message during the game (e.g. "Paused").                         | `0x6CFF6C` | `BlueGreenLT   = 0xFFFFFF` |
| `Light`         | Selected menu elements and tooltips for them.                           | `0xFFD700` | `Light         = 0xFFFFFF` |
| `Neutral`       | Unselected *highlighted* menu elements/text editing cursor.             | `0xEE9C00` | `Neutral       = 0xFFFFFF` |
| `Border`        | Borders of various menu/NETRICSA boxes.                                 | `0x5C7A99` | `Border        = 0xFFFFFF` |
| `ConBorder`     | Bottom line of the opened console.                                      | `0x5C7A99` | `ConBorder     = 0xFFFFFF` |
| `ConText`       | Text in the console.                                                    | `0x64B4FF` | `ConText       = 0xFFFFFF` |
| `CompText`      | Text in NETRICSA.                                                       | `0x64B4FF` | `CompText      = 0xFFFFFF` |
| `CompClouds`    | Background clouds in NETRICSA.                                          | `0x5C7A99` | `CompClouds    = 0xFFFFFF` |
| `CompFloor`     | Floor model in NETRICSA.                                                | `0x5A8EC2` | `CompFloor     = 0xFFFFFF` |

### Fonts
Properties under the `[Fonts]` section.

| Key | Purpose | Default value | Example |
| --- | ------- | ------------- | ------- |
| `FontMedium`       | Font file for medium-sized menu text, e.g. game options.     | `Fonts\Display3-normal.fnt` | `FontMedium = "MyFonts\Medium.fnt"` |
| `FontBig`          | Font file for capitalized menu text, e.g. main menu buttons. | `Fonts\Display3-caps.fnt` | `FontBig = "MyFonts\Big.fnt"` |
| `FontTitle`        | Font file for the capitalized title of the current menu.     | `Fonts\Title2.fnt` | `FontTitle = "MyFonts\Title.fnt"` |
| `FontSmallAspect`  | Width multiplication factor for the small menu font, e.g. server list entries. | `1.0` | `FontSmallAspect = 0.6` |
| `FontMediumAspect` | Width multiplication factor for the medium menu font, e.g. game options.       | `0.75` | `FontMediumAspect = 1.25` |
| `FontBigAspect`    | Width multiplication factor for the big menu font, e.g. main menu buttons.     | `1.0` | `FontBigAspect = 0.75` |
| `FontTitleAspect`  | Width multiplication factor for the menu title font.                           | `1.0` | `FontTitleAspect = 2` |

# Creating HUD color presets
You can create your own color presets for the Advanced HUD plugin, which can then be selected from the in-game menu alongside the stock presets.

These color themes work best with **The First Encounter** or **Seriously Warped Deathmatch** HUD themes due to the monochrome HUD icons but you may also create color presets for other themes as long as you keep the color of the icons fully white (`0xFFFFFF` value).

Color presets are stored in `Scripts/ClassicsPatch/HUDColorPresets` and you're free to add your presets to it right in the game folder with any filenames (as long as they don't replace existing ones).

1. Create `Scripts/ClassicsPatch/HUDColorPresets` folder structure inside the game or the mod folder, if there isn't one already.
2. Create a new text file with a `.des` extension (e.g. `MyColorPreset.des`) and write your preset name into it that will be displayed alongside other presets in-game (e.g. `My Color Preset`).
3. Create another text file with the same name but with a `.ini` extension (e.g. `MyColorPreset.ini`).
4. Open this config file and configure HUD colors using the console commands described on [this page](Commands-02-HUD-settings#hud-themes). For example:
```
ahud_iColorBase   = 0xFF9F5F; // Base color of the interface, e.g. borders and player stats
ahud_iColorIcon   = 0xFF5F5F; // Normal icons, e.g. health, armor and weapon on screen
ahud_iColorNames  = 0x5F9FFF; // Player names in the player list and player tags
ahud_iColorWeapon = 0xBF5F5F; // Weapon icons in the weapon selection list
ahud_iColorSelect = 0xFFDF00; // Selected element, e.g. weapon in the selection list or current ammo in the bottom right row
ahud_iColorMax    = 0xFFFFFF; // The "over top" value, e.g. health above 100
ahud_iColorTop    = 0xFF7FFF; // The "top" value, e.g. health in the 50-100 range
ahud_iColorMid    = 0xBF8FBF; // The "middle" value, e.g. health in the 25-49 range
ahud_iColorLow    = 0x7F7F7F; // The "low" value, e.g. health and ammo close to 0
```

# Adding custom poses and items for photo mode
You can create additional poses and items for the player to hold for the photo mode by creating extra config files for each of them.

## Photo mode items
Items can be added by creating `.amc` configs under the `Scripts/ClassicsPatch/PhotoMode/Items/` directory. These `.amc` configs are identical in structure to those that define player models inside the `Models/Player/` directory.

One key difference from player models though is that photo mode items support a variety of extra properties that can be applied when constructing the models.

| Property     | Meaning | Example |
| ------------ | ------- | ------- |
| `BaseOffset` | Item position offset relative to the hands. Only affects the base model, even when called from inner attachment blocks. | `BaseOffset: 0.05; 0.1; -0.2` |
| `BaseRotate` | Item rotation offset relative to the hands. Only affects the base model, even when called from inner attachment blocks. | `BaseRotate: -30; 0; 1.5` |
| `Offset`     | Position offset of the current model attachment relative to its parent model. | `Offset: -0.1; 0; 0.05` |
| `Rotate`     | Rotation offset of the current model attachment relative to its parent model. | `Rotate: 180; -12.5; 0` |
| `Stretch`    | Relative size of the current model or one of its attachments. If set before adding any attachments to a model, the attachments don't scale with that model. | `Stretch: 2; 1.5; 2` |
| `Blend`      | Color blending of the current model or one of its attachments. | `Blend: 0xFF0000FF` |

### Custom item example
`Scripts/ClassicsPatch/PhotoMode/Items/GuitarExample.amc`
```
Name: Guitar
{
  BaseOffset: -0.15; -0.4; -0.2
  BaseRotate: 100; 3; 27

  Model:   TFNM Models\Editor\MusicHolder.mdl
  Texture: TFNM Models\Editor\MusicHolder.tex
  Stretch: 0.45; 0.45; 0.45
}
```
`Scripts/ClassicsPatch/PhotoMode/Poses/GuitarPose.ini`
```ini
[Playing guitar]
LegsAnim=12
LegsFrame=0
BodyAnim=35
BodyFrame=5
BodyH=-10
BodyP=-15
BodyB=-15
```

<details>
<summary>"Guitar" item in the left hand of the "Rocking Ryan" player model with the new "Playing guitar" pose</summary>

![Rocking Ryan with a custom "Guitar" item in the left hand](PhotoModeItemExample.jpg)

</details>

<details>
<summary>Same item but adjusted for the "Serious Sam" player model</summary>

```
Name: Guitar
{
  BaseOffset: -0.1; -0.45; -0.1
  BaseRotate: 100; 3; 10

  Model:   TFNM Models\Editor\MusicHolder.mdl
  Texture: TFNM Models\Editor\MusicHolder.tex
  Stretch: 0.45; 0.45; 0.45
}
```

</details>

## Photo mode poses
Poses can be added by creating `.ini` configs under the `Scripts/ClassicsPatch/PhotoMode/Poses/` directory. Each config may contain as many poses as you want and all of them are loaded by loading config files in alphabetical order and then loading poses from each config in order of appearance.

Each pose is defined by its name in the INI config section (e.g. `[My pose]`) and consists of variables underneath it that set a specific animation frame for a specific body part, including their rotations.

Currently, you may only set a specific animation frame for the legs model and the body model, and additionally rotate the body model attachment relative to the legs.

| Variable    | Meaning | Example based on "Serious Sam" model |
| ----------- | ------- | ------------------------------------ |
| `LegsAnim`  | Selected animation for the legs model (the main entity model, usually called `Player.mdl` in default player skins). | `LegsAnim = 16` (`CROUCH_WALKBACK` animation) |
| `LegsFrame` | Selected frame inside of the selected legs animation. | `LegsFrame = 7` (sitting on the right knee) |
| `BodyAnim`  | Selected animation for the body model (the first attachment of the legs model, usually called `Body.mdl` in default player skins). | `BodyAnim = 55` (`KEYLIFT` animation) |
| `BodyFrame` | Selected frame inside of the selected body animation. | `BodyFrame = 8` (holding an item with both hands) |
| `BodyH`     | Relative "Heading" rotation of the body attachment in degrees (rotation around the Y axis when facing forward). | `BodyH = -10` (turned slightly to the right - clockwise) |
| `BodyP`     | Relative "Pitch" rotation of the body attachment in degrees (rotation around the X axis when facing forward).   | `BodyP = 10` (tilted slightly up) |
| `BodyB`     | Relative "Banking" rotation of the body attachment in degrees (rotation around the Z axis when facing forward). | `BodyB = 0` (left as is) |

> [!IMPORTANT]
> Keep in mind that due to limitations of prebaked model animations, each pose you create may look very differently depending on the player model. If you wish to make the pose look correctly on as many models as possible, you may want to set them up based on the default **Serious Sam** model. That way its animations will match most of other default player models and maybe some user-created ones (if they have animations that mimic the default player models).

> [!NOTE]
> Photo mode poses aren't limited to just vanilla player models. They can be applied to any user-made skin, including mods that construct the player out of different models entirely with their own sets of animations that can be used in poses (as long as the player entity still uses MDL models and not SKA models).

### Custom pose example
`Scripts/ClassicsPatch/PhotoMode/Poses/Example.ini`
```ini
[Offering]
LegsAnim  = 16
LegsFrame = 7
BodyAnim  = 55
BodyFrame = 8
BodyH = -10
BodyP = 10
BodyB = 0
```

<details>
<summary>Pose above with the "Serious Bomb" item in the right hand</summary>

![Offering pose with "Serious Bomb" item in the right hand](PhotoModePoseExample.jpg)

</details>
