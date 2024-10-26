> **Serious Sam Classics Patch** supports all mods for the vanilla game. But there are also new features available for modders, who wish to utilize the new executable and its features.

> The API includes features that can be utilized either through traditional mods (by modifying `Entities` or `Game` libraries) or by user plugins for different purposes.

> Features described here can be used anywhere whenever you wish to interact with the core API.

# API utilization
You can utilize patch functionality in your own mod or user plugins by using the [Classics Patch API](../../API).

Simply link the `lib/classicscore.lib` library to your project and include `include/classicspatch_api.h` header to any source file in order to use new functions.

```cpp
// Include Classic Patch API
#include "API/include/classicspatch_api.h"

void SomeMethod()
{
  // Hook pointer to the API through the "CoreAPI" shell symbol (HookSymbolAPI method)
  // Or directly via the Core library handle (HookLibraryAPI method)
  if (!HookSymbolAPI() && !HookLibraryAPI())
  {
    // Could not hook the pointer (API is unavailable)
    return;
  }
};
```

# Patch detection
In order to determine whether your mod is being played with Classics Patch or not, you can try checking for the presence of the `ClassicsPatchAPI` symbol like this:

```cpp
CShellSymbol *pssAPI = _pShell->GetSymbol("ClassicsPatchAPI", TRUE);

if (pssAPI != NULL) {
  // Playing with the patch
} else {
  // Playing without the patch
}
```

Alternatively, just calling special API hooking methods should be enough to check if API can be accessed. But it requires a definition of a pointer to the API that's declared within the `CoreAPI.h` header.

```cpp
// Main API file
#include "API/CoreAPI.h"

// Define pointer to the API
CCoreAPI *_pCoreAPI = NULL;

void SomeMethod()
{
  if (HookSymbolAPI() || HookLibraryAPI()) {
    // Playing with the patch
  } else {
    // Playing without the patch
  }
};
```

# Interaction via code
Aside from the API, Classics Patch includes a special interface that can be accessed by another shell symbol: `CoreVarData`.

It contains a pointer to a structure that can be used to determine which patch features are being used (by checking "Variable data") and setup own features for better compatibility with the patch (by setting "Modifiable data").

All you need is to copy a [single header file](../../CoreLib/blob/main/API/CoreVariables.h) from the API and include it somewhere in your mod. Then call `GetVarData()` to get access to variable and modifiable data.

For example, this is how you can add custom difficulties to menus that you implement in your mod:

```cpp
// Include standalone header
#include "CoreVariables.h"

// Define pointer to variable data
CCoreVariables *_pVarData = NULL;

// Call this method just once upon initializing CGame
void GetVarData(void) {
  _pVarData = GetVarData();
};

// Setup custom difficulties
void SetupDifficulties(void) {
  // No variable data
  if (_pVarData == NULL) return;

  _pVarData->aGameDiffs.New(4);

  _pVarData->aGameDiffs[0] = Difficulty(0, "Story mode", "time to relax");
  _pVarData->aGameDiffs[1] = Difficulty(1, "Normal",     "recommended experience");
  _pVarData->aGameDiffs[2] = Difficulty(2, "Hard",       "you like a good challenge, don't you?");

  // This difficulty is hidden until 'gam_bSecretDifficulty' is set to 1
  _pVarData->aGameDiffs[3] = Difficulty(3, "Say goodbye", "for the worthy", "gam_bSecretDifficulty");
};
```

# Interaction via config files
If you don't have access to the code for whatever reason, you can modify patch behavior by creating configuration files that will be automatically loaded by the patch.

## Modifiable data
These properties can be set in `Data/ClassicsPatch/ModData.ini` config file to toggle specific patch functionality, in case you intend to implement your own workarounds for players without Classics Patch, or to fix existing closed-source mods.

| Key | Description | Example |
| --- | --- | --- |
| `AdjustFOV` | Adjusts FOV of any `CPerspectiveProjection3D` to rely on vertical FOV instead of horizontal one. That includes player view and weapon viewmodels. | `AdjustFOV = 0` |
| `AdjustAR` | Sets `dp_fWideAdjustment` variable for the `CDrawPort` that's used for rendering the world and anything on top of it depending on its aspect ratio (e.g. for fixing HUD overlapping). | `AdjustAR = 0` |
| `ProperTextScaling` | Adapts menu text (on labels, buttons etc.) to selected aspect ratio of the resolution by scaling it relative to the screen height instead of width. | `ProperTextScaling = 0` |
| `MenuTextScale` | Additional multiplication of menu text scale. In case it appears too big or too small in the patch, as opposed to vanilla. | `MenuTextScale = 0.75` |

## Custom difficulties
You can configure which difficulties the mod can have by creating configs similar to [level categories](How-to-Setup-instructions#Custom-level-categories).

1. Create `Data/ClassicsPatch/Difficulties` folder structure inside the game or the mod folder, if there isn't one already.
2. Create a new text file with a `.des` extension (e.g. `01_SuperEasy.des`) and write your difficulty name into it that will be displayed in-game (e.g. `Super Easy`).
  - You can also add optional description on the second line that will be displayed upon hovering over the difficulty.
3. Create another text file with the same name but with an `.ini` extension (e.g. `01_SuperEasy.ini`).
4. Open it with any text editor and set any of the variables listed below.

| Key | Description | Example |
| --- | --- | --- |
| `Level` | Difficulty level that will be passed into the `gam_iStartDifficulty` console command. Standard difficulties range from `-1` to `5` (from **Tourist** to **Mental**). | `Level = -1` |
| `UnlockCommand` | Console command that needs to be set to `1` in order to display this difficulty. Standard **Mental** difficulty uses `sam_bMentalActivated` command. | `UnlockCommand = ""` |
| `Flash` | Toggle name flashing in the singleplayer difficulty list. This is enabled for the standard **Mental** difficulty. | `Flash = 1` |
