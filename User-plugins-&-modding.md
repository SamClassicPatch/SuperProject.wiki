This Serious Sam patch supports all mods for the vanilla game. But there are also new features available for modders, who wish to utilize the new executable and its features.

The API includes features that can be utilized either through traditional mods (by modifying `Entities` or `Game` libraries) or by user plugins for different purposes.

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

```cpp
// DON'T do this (using local variable)
//   This stores the symbol in the global scope of the plugin's memory
static INDEX _bRedScreen = TRUE;

// DO this (using plugin symbol class)
//   This stores only a reference to the symbol in the global scope of the plugin's memory
static CPluginSymbol _psRedScreen(SSF_PERSISTENT | SSF_USER, INDEX(1));

// Registering inside module's entry point
MODULE_API void Module_Startup(void)
{
  // DON'T do this (using Serious Engine method)
  //   This declares the symbol directly in the shell with the pointer to the variable
  _pShell->DeclareSymbol("persistent user INDEX sam_bRedScreenOnDamage;", &_bRedScreen);

  // DO this (using plugin API method)
  //   This registers the symbol through the API and stores it in memory space of a library/executable that initialized the Core library
  _psRedScreen.Register("sam_bRedScreenOnDamage");
};
```

`CPluginSymbol` constructor arguments are as follows:

| Argument | Description | Example |
| --- | --- | --- |
| 1. **Symbol flags** | These are the flags used by the shell itself to see what this symbol is supposed to be. | The flags may only be `SSF_PERSISTENT` (saves values in "Scripts/PersistentSymbols.ini" upon quitting the game), `SSF_USER` (listed in the console) and `SSF_CONSTANT` (values cannot be changed via the console/shell). |
| 2. **Default value** | The default value that's going to be set to the symbol upon registering. If it's been loaded from `PersistentSymbols.ini`, the value won't be rewritten upon registering it again. | It can either be an `INDEX`, a `FLOAT` or a `const char *` value. |

`CPluginSymbol::Register()` arguments are as follows:

| Argument | Description | Example |
| --- | --- | --- |
| 1. **Symbol name** | The name that will be used to access the symbol value, i.e. the console command name. | `"iMySymbol"` |
| 2. **Pre-function** | Shell function to call before modifying the symbol (the only argument the C++ function under that shell symbol has is a pointer to the registered symbol value). Can be left empty (`""`) or unspecified altogether (only if **post-function** isn't specified). | `"MyPreFunc"` |
| 3. **Post-function** | Shell function to call after modifying the symbol (the only argument the C++ function under that shell symbol has is a pointer to the registered symbol value). Can be left empty (`""`) or unspecified altogether. | `"MyPostFunc"` |

To retrieve a value from the symbol, use `GetIndex()`, `GetFloat()` or `GetString()` of `CPluginSymbol`, depending on which type the default value is. Calling the wrong method will cause undefined behavior!

### Function symbols

```cpp
// Registering inside module's entry point
MODULE_API void Module_Startup(void)
{
  // DON'T do this (using Serious Engine method)
  _pShell->DeclareSymbol("user void cht_CreateWeapon(INDEX);", &CreateWeapon);

  // DO this (using plugin API method)
  GetPluginAPI()->RegisterMethod(TRUE, "void", "cht_CreateWeapon", "INDEX", &CreateWeapon);
};
```

`CPluginAPI::RegisterMethod()` arguments are as follows:

| Argument | Description | Example |
| --- | --- | --- |
| 1. **User visibility** | Marks the symbol function as "user", making it visible in the symbol list in the console upon typing a part of its name and pressing `Tab`. | `TRUE` or `FALSE` |
| 2. **Function return type** | The value of which type will be returned from the function upon executing it. | May only be `"void"`, `"INDEX"`, `"FLOAT"` or `"CTString"` (matching the C++ types). |
| 3. **Symbol name** | The name that will be used to call the function, i.e. the console command name. | `"MyCommand"` |
| 4. **Function arguments** | Argument types that should be passed into the C++ function upon call. It can either be `"void"` for no arguments or a sequence of `INDEX`, `FLOAT` and `CTString`. | `"FLOAT"`, `"INDEX, INDEX"`, `"CTString, INDEX, FLOAT, FLOAT"` etc. |
| 5. **Pointer to the function** | Here you specify a pointer to the function that will be called upon executing the shell command. It should have matching return type and argument types! | `&MyCommand` |