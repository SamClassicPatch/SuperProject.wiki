# Installation
Simple installation process. To insure that you're installing a correct version of the patch for your game, remember that `TFE` and `TSE` stand for games (**The First Encounter** and **The Second Encounter** respectively), while `1.05` and `1.07` stand for engine version.

1. Download desired version of the patch (`TFE1.05_<date>.zip` or `TSE1.07_<date>.zip` for Steam).
2. Navigate to the game folder and extract contents of the ZIP archive into it.
3. Agree to replace existing files (original game files, such as DLL files, are included with an `_OG` suffix at the end of their names).

# Setup
Various things you may want to set up before playing the game.

## Configuration file
**Serious Sam Classics Patch** includes features that can only be customized before launching the game. For that, you can create a special config file at `Data/ClassicsPatch/Config.ini` within the game directory and add properties to it that will be used upon starting any application.

The config file should contain a pair of strings separated by an assignment operator (`=`), like this: `key=value`. No quotes or any special symbols are required around the key or the value because it only searches for the first occurrence of the assignment operator and divides the line into two parts. If the assignment operator is missing or the line is otherwise invalid, it will be skipped.

### Global properties
These properties are usable in any game.

| Key | Description | Example |
| --- | --- | --- |
| `DPIAware` | Can be used to disable DPI awareness of the game window, making it scale according to the Windows setting for a monitor. | `DPIAware=0` |
| `ExtendedFileSystem` | Can be used to disable extensions to the file system, e.g. content loading from other directories. | `ExtendedFileSystem=0` |

### The Second Encounter properties
These properties are only usable in patches for **The Second Encounter**.

| Key | Description | Example |
| --- | --- | --- |
| `CustomMod` | Overrides custom library loading. Anything but `0` will use `Entities`, `Game` and `GameGUI` libraries with a `_Custom` suffix in the base game and mods without custom DLL files. **Only for v1.07!** | `CustomMod=0` |
| `TFEDir` | Specifies a path to **Serious Sam Classic: The First Encounter** for loading its content. | `TFEDir=C:\SeriousSamTFE` |

## Playing The First Encounter content in The Second Encounter
Before launching the game, locate installation directory with **Serious Sam Classic: The First Encounter** and copy full path to it.

There are a few ways of setting up the game:
- Open aforementioned `Data/ClassicsPatch/Config.ini` within the game directory and add a property to it like this: `TFEDir=full path to TFE without quotes`.
- Create a shortcut to the game executable (`SeriousSam_Custom.exe`) and add a launch argument to it like this: `+tfe "full path to TFE in quotes"`
- Start the game, go to patch customization settings under **Options** -> **Classics Patch** and type in the full path to TFE into "The First Encounter directory", then restart the game.

### Note
- If you have a localized version of **The First Encounter** and the content doesn't seem to be translated, try copying GRO packages with localization (e.g. `1_00_Texts_RUS.gro`) into **The Second Encounter** directory or any extra content directory.

## Loading extra content
To load extra content in your game, you can specify a list of relative and absolute paths on your hard drive with extra GRO files.

This feature is useful for when you have multiple instances of the game build but don't want to copy the same content across every game folder or when you want to organize the files instead of keeping everything in the root folder.

To do this, create a `Data/ContentDir.lst` text file within the game folder and add paths to it like this:
```
Content\ - Loads GRO files from the 'Content' directory within the game folder.
..\Storage\ - Loads GRO files from a directory next to the game folder.
D:\SeriousSamMaps\ - Loads GRO files from a directory on some drive.
```

## Custom level categories
You can create your own level categories to separate levels from one huge pile.

1. Create `Data/ClassicsPatch/LevelCategories` folder structure inside the game or the mod folder, if there isn't one already.
2. Create a new text file with a `.des` extension (e.g. `00_MyMaps.des`) and write your category name into it that will be displayed in-game (e.g. `MY COOL MAPS`).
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
