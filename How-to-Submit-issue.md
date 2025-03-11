> Experienced a bug? Have an idea or a question? You can submit a new issue! But make sure to read these guidelines first.

# Important!
Before submitting any issue, make sure that the problem you are facing is happening on the **latest** version of the patch! If you're unsure whether or not you have the latest version installed, you can always [download it again from here](../releases/latest).

> [!IMPORTANT]
> - If your issue describes a bug that has already been fixed or a feature that already exists in the newest version, it will be disregarded.
> - If you have multiple problems with the patch, create separate issues (under appropriate repositories) instead of grouping all of them under a single one.

# Where does my issue belong?
**Serious Sam Classics Patch** consists out of multiple projects that reside under their own repositories. So, in order to make the job of resolving issues easier, it's advised to submit your issue under a relevant repository instead of `SuperProject`.

- [`CoreLib`](../../CoreLib/issues) - for issues related to base functionality (mostly for programmers):
  - Core, plugin and Game APIs
  - Compatibility with specific engine versions
  - Plugin management
  - Networking functionality, such as chat commands, extension packets, voting system etc.
  - Query manager & master servers
- [`DedicatedServer`](../../DedicatedServer/issues) - for issues related specifically to dedicated server application from Classics Patch and **not** servers or multiplayer in general.
- [`EnginePatches`](../../EnginePatches/issues) - for issues related to world conversions and function patching (mostly for programmers).
- [`ExamplePlugin`](../../ExamplePlugin/issues) - for issues related to user plugin development.
- [`GameExecutable`](../../GameExecutable/issues) - for issues related to the main game client and its menus.
- [`Mod`](../../Mod/issues) - for issues related to entities and gameplay using custom mod libraries (`Entities_Custom`, `Game_Custom`, `GameGUI_Custom`, `ClassicsExtras_Custom`).
- [`PatchedGui`](../../PatchedGui/issues) - for issues related to new texture creation and Classics Patch integration into vanilla tool applications.
- [`Plugins`](../../Plugins/issues) - for issues related to specific plugins that ship with Classics Patch.
- [`Shaders`](../../Shaders/issues) - for issues related to custom Shaders library for SKA models in Serious Engine 1.07.
- [`WorldEditor`](../../WorldEditor/issues) - for issues related specifically to Serious Editor application from Classics Patch.

If you're unsure where it belongs or it doesn't belong to any of these repositories, [`SuperProject`](../issues) repository is fine.

> [!TIP]
> If you've noticed an error in some translation of the patch, issues related to localization should be subitted to `SuperProject` repository, preferably with a suggested fix for the line.

# Can I ask for a new feature for mappers, e.g. an entity?
**No.** This patch focuses primarily on players and not mod makers. And, in my opinion, it will just be a hassle for an average player to have to install the patch as well just to play your level.

When it comes to new entities specifically, you can simply create a [separate entity pack](https://github.com/DreamyCecil/SE1-ExampleEntitiesLib) with it. If you need more than a simple standalone entity, make a mod.

And if you for some reason *really* want your level/mod to interact with the patch, you can follow [this guide](How-to-Mod-compatibility) on how to do it. Though ideally I wouldn't recommend relying on **Classics Patch**, especially when a new update can easily break compatibility with everything.
