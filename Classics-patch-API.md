This Serious Sam patch supports all mods for the vanilla game. But there are also new features available for modders, who wish to utilize the new executable and its features.

The API includes features that can be utilized either through traditional mods (by modifying `EntitiesMP` or `GameMP`) or by user plugins for different purposes.

See [`ExamplePlugin`](https://github.com/SamClassicPatch/ExamplePlugin) repository for the example of a plugin library.

## API utilization
You can utilize the API in your own mod or user plugins by including the entirety of the [API folder](https://github.com/SamClassicPatch/CoreLib/tree/master/API) with all of the header files into your mod and try to hook the API pointer like this:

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