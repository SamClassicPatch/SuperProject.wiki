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

Instead of declaring variable symbols using Serious Engine methods like this:
```cpp
static INDEX _bRedScreen = TRUE;
_pShell->DeclareSymbol("persistent user INDEX sam_bRedScreenOnDamage;", &_bRedScreen);
```

You're supposed to register them like this:
```cpp
// Plugin symbol class
static CPluginSymbol _psRedScreen(SSF_PERSISTENT | SSF_USER, INDEX(1));

// Registering inside module's entry point
MODULE_API void Module_Startup(void)
{
  _psRedScreen.Register("sam_bRedScreenOnDamage");
};
```

- In the first example the symbol is being stored in global scope of the plugin's memory and being declared directly in the shell with the pointer to the variable.

- In the second example only a reference to the symbol is stored in global scope of the plugin's memory using a special `CPluginSymbol` class, with an actual symbol being registered through the API and stored in memory space of a library/executable that initialized `Core` library.

The `CPluginSymbol` constructor method arguments are as follows:
1. **Symbol flags:** These are the flags used by the shell itself to see what this symbol is supposed to be. You're only able to use 3 flags:
```
  SSF_PERSISTENT - marks symbols as "persistent", the values of which will be saved in "Scripts/PersistentSymbols.ini" upon quitting the game.
  SSF_USER - marks symbols as visible for the user. When you type symbol name in the console and press `Tab`, the symbol will appear in the list if it starts with text that's been entered.
  SSF_CONSTANT - marks symbols as being "constant" (i.e. unchangable). The values of these symbols cannot be changed via the console/shell but they can be changed directly via the variable in code.
```
2. **Default value:** The default value that's going to be set to the symbol upon registering. If it's been previously loaded from `PersistentSymbols.ini`, the value won't be rewritten upon registering it again. It can be either of these types:
```
  const INDEX  - may be specified as 0, 0xFF, -1 etc.
  const FLOAT  - may be specified as 0.0f, 1e6f, -1.5f etc.
  const char * - may be specified as "", "Hello, world!", "\\\\" (inserts two slashes, which are preserved upon registering without turning into a singular one) etc.
```

The `CPluginSymbol::Register()` method arguments are as follows:
1. **Symbol name:** This is the name that will be used to access the symbol value, i.e. console command name.
2. **Pre-function:** Shell function to call before modifying the symbol (the only argument the C++ function under that shell symbol has is a pointer to the registered symbol value). Can be left empty (`""`) or unspecified altogether (only if **post-function** isn't specified).
3. **Post-function:** Shell function to call after modifying the symbol (the only argument the C++ function under that shell symbol has is a pointer to the registered symbol value). Can be left empty (`""`) or unspecified altogether.

To retrieve a value from the symbol, use `GetIndex()`, `GetFloat()` or `GetString()` of `CPluginSymbol`, depending on which type the default value is. Calling the wrong method will cause undefined behavior!

### Function symbols

Instead of declaring function symbols using Serious Engine methods like this:
```cpp
_pShell->DeclareSymbol("user void cht_CreateWeapon(INDEX);", &CreateWeapon);
```

You're supposed to register them like this:
```cpp
GetPluginAPI()->RegisterMethod(TRUE, "void", "cht_CreateWeapon", "INDEX", &CreateWeapon);
```

- Right now it's not a strict requirement to register functions via the plugin API but it's encouraged for consistency! Also these methods might be changed in the future for better plugin support, making traditional symbol declaration obsolete.

The `CPluginAPI::RegisterMethod()` method arguments are as follows:
1. **User visibility:** Marks the symbol function as "user", making it visible in the symbol list in the console upon typing a part of its name and pressing `Tab`. Can either be `TRUE` or `FALSE`.
2. **Function return type:** Self-explanatory. It may only be `"void"`, `"INDEX"`, `"FLOAT"` or `"CTString"` (matching the C++ types).
3. **Symbol name:** This is the name that will be used to call the function, i.e. console command name.
4. **Function arguments:** Argument types that should be passed into the C++ function upon call. It can either be `"void"` for no arguments or a sequence of `INDEX`, `FLOAT` and `CTString`. For example: `"FLOAT"`, `"INDEX, INDEX"`, `"CTString, INDEX, FLOAT, FLOAT"` etc.
5. **Pointer to the function:** Here you specify a pointer to the function that will be called upon executing the shell command. It should have matching return type and argument types!