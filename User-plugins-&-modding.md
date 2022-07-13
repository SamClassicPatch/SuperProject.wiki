This Serious Sam patch supports all mods for the vanilla game. But there are also new features available for modders, who wish to utilize the new executable and its features.

The API includes features that can be utilized either through traditional mods (by modifying `EntitiesMP` or `GameMP`) or by user plugins for different purposes.

See [`ExamplePlugin`](https://github.com/SamClassicPatch/ExamplePlugin) repository for the example of a plugin library.

# Common features

Features that can be used anywhere whenever you wish to interact with the API.

## API utilization
You can utilize the API in your own mod or user plugins by including all of the header files from the [API folder](https://github.com/SamClassicPatch/CoreLib/tree/master/API) into your project and try to hook the API pointer like this:

```cpp
// Main API file
#include "API/CoreAPI.h"

// Define pointer to the API that's declared inside "CoreAPI.h"
CCoreAPI *_pCoreAPI = NULL;

void SomeMethod()
{
  // Hook pointer to the API through the "CoreAPI" shell symbol (HookSymbolAPI method)
  // Or directly via the executable module handle (HookExecutableAPI method)
  if (!HookSymbolAPI() && !HookExecutableAPI())
  {
    // Could not hook the pointer (API is unavailable)
    return;
  }
};
```

## Patch detection for mods
In order to determine whether or not your mod is being played with this Serious Sam Classics patch, you can try checking for the existence of `CoreAPI` symbol like this:

```cpp
CShellSymbol *pssAPI = _pShell->GetSymbol("CoreAPI", TRUE);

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
  if (HookSymbolAPI() || HookExecutableAPI()) {
    // Playing with the patch
  } else {
    // Playing without the patch
  }
};
```

# User plugins

Features and special techniques for custom user plugins.

## Shell symbol registering

When registering custom shell symbols to use within your plugins, be aware that you **cannot** define variables for the symbols within the plugin's memory space.

Plugins are released from memory automatically right before cleaning up Serious Engine, which is supposed to save symbols marked as `persistent` into the `Scripts/PersistentSymbols.ini`. Since plugins are getting erased from memory, values of the plugin symbols become inaccessible, leading to crashes related to memory access violation upon quitting the game or tool applications, potentially messing up your game files.

### Variable symbols

Instead of declaring variable symbols using shell methods like this:
```cpp
_pShell->DeclareSymbol("persistent user INDEX sam_bRedScreenOnDamage;", &_bRedScreen);
```

You're supposed to register them like this:
```cpp
GetPluginAPI()->RegisterSymbol(SSF_PERSISTENT | SSF_USER, "INDEX", "sam_bRedScreenOnDamage", "1", "", "", _bRedScreen);
```

In the first example the symbol is directly being declared in the shell with the pointer to the variable (`&_bRedScreen`) being passed to be used as a reference of where the value is stored, which would be within plugin's memory space.

In the second example a special plugin API method is being used, which takes specific arguments instead of a declaration command.

The `CPluginAPI::RegisterSymbol()` method arguments are as follows:
1. **Symbol flags:** These are the flags used by the shell itself to see what this symbol is supposed to be. You're only able to use 3 flags:
```
  SSF_PERSISTENT - marks symbols as "persistent", the values of which will be saved in "Scripts/PersistentSymbols.ini" upon quitting the game.
  SSF_USER - marks symbols as visible for the user. When you type symbol name in the console and press `Tab`, the symbol will appear in the list if it starts with text that's been entered.
  SSF_CONSTANT - marks symbols as being "constant" (i.e. unchangable). The values of these symbols cannot be changed via the console/shell but they can be changed directly via the variable in code.
```
2. **Symbol type:** The variable type. It may only be `"INDEX"`, `"FLOAT"` or `"CTString"` (matching the C++ types).
3. **Symbol name:** This is the name that will be used to access the symbol value, i.e. console command name.
4. **Default value:** The default value that's going to be set to the symbol upon registering. If it's been previously loaded from `PersistentSymbols.ini`, the value won't be rewritten upon registering it again.
```
  Integer (INDEX) values may be specified as "0", "0xFF", "-1" etc.
  Float (FLOAT) values may be specified as "0.0", "1e6", "-1.5" etc.
  Strings (CTString) may be specified as "\"\"", "\"Hello, world!\"", "\"\\\\\"" (inserts two slashes, which then turn into a singular one upon registering) etc.
    Strings should always have extra quotation marks around the value!
```
5. **Pre-function:** Shell function to call before modifying the symbol (the only argument the C++ function under that shell symbol has is a pointer to the registered symbol value). Can be left empty (`""`).
6. **Post-function:** Shell function to call after modifying the symbol (the only argument the C++ function under that shell symbol has is a pointer to the registered symbol value). Can be left empty (`""`).
7. **Pointer to the value:** Here you specify a pointer variable that will eventually point to the symbol value. It may only be `INDEX *`, `FLOAT *` or `CTString *`, depending on which **symbol type** has been specified.