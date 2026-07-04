# API Reference

All public functions and globals provided by the ServerAutoloader (`main.cs`). Everything here lives in the `LiFx` package, which is active for the whole server lifetime.

## Callback system

### `LiFx::registerCallback(%hookArray, %function, %object)`

Registers a callback on a hook. See the [Hooks Reference](hooks.md) for the list of hooks.

| Parameter | Description |
|---|---|
| `%hookArray` | The hook to attach to, e.g. `$LiFx::hooks::onSpawnCallbacks`. |
| `%function` | Name of the function (or object method) to call. |
| `%object` | *(optional)* A `ScriptObject`; when given, the callback is invoked as `%object.call(%function, ...)`, so the method receives `%this` first. |

Duplicate registrations of the same function/method are ignored, so calling this from code that may run twice is safe.

### `LiFx::executeCallback(%hookArray, %arg1, ..., %arg5)`

Invokes every callback registered on a hook, passing up to five arguments. The framework calls this for you at the appropriate times; mods can also define **their own hooks** and fire them:

```torquescript
// Define a custom hook (do this once, at file scope):
$MyMod::hooks::onTreasureFound = JettisonArray("onTreasureFound");

// Other mods can register on it:
LiFx::registerCallback($MyMod::hooks::onTreasureFound, "handler", OtherMod);

// Fire it:
LiFx::executeCallback($MyMod::hooks::onTreasureFound, %player, %loot);
```

## Database registration

Covered in depth in [Objects & Recipes](objects-and-recipes.md).

### `LiFx::registerObjectsTypes(%object, %modName)`

Registers a custom object type (item, container, device, …). `%object` is a `ScriptObject` with `class = ObjectsTypes;`. The insert is appended to `sql/dump.sql`; duplicates are skipped. An invalid object stops the server with an error naming `%modName`.

### `LiFx::registerRecipe(%recipe, %modName)`

Registers a crafting recipe (a `ScriptObject` with `class = Recipes;` plus a `Requirements` array). Validates that `SkillDepends` plus all requirement `Influence` values total exactly **100** — otherwise the server stops with an error naming `%modName`. On success the recipe and its requirement objects are consumed (deleted).

### `LiFx::RecipeRequirement(%materialObjectTypeID, %quality, %influence, %quantity, %isRegionItemRequired)`

Convenience constructor returning a requirement object to push onto a recipe's `Requirements` array.

## Mod loading

You normally never call these yourself — the framework runs them at startup — but they are useful to understand and are available for advanced use.

| Function | Description |
|---|---|
| `loadMods()` | Rebuilds `sql/dump.sql` from the pristine `art/dump.sql`, then loads all mods from `mods/`. |
| `loadModsRecursivelyInFolder(%rootFolder)` | Loads every `mod.cs` one directory deep under `%rootFolder`, then extracts/executes the AutoloadConfig. |
| `loadRecursivelyInFolder(%rootFolder, %pattern)` | Generic loader: executes every file matching `%rootFolder/*/%pattern`. Prefers compiled `.dso` files when the matching `.cs` source is absent. |
| `LiFx::unpackAutoloadConfig(%overwrite)` | Extracts `AutoloadConfig.cs` from `art.zip` into `mods/` if missing (or when `%overwrite` is true / the installed config is older than the framework), backing up the previous one to `AutoloadConfig.cs.bak`, then executes it. |
| `LiFx::execAutoloadConfig()` | Executes `mods/AutoloadConfig.cs`. |

### The `activatePackage` override

The framework wraps the engine's `activatePackage()`. Besides keeping the `LiFx` package on top of the package stack, it auto-registers your mod: if the activated package has a same-named `ScriptObject` with a `setup` method, that method is registered on the `mods` hook. This is why a mod only needs `activatePackage(ExampleMod);` at the end of its `mod.cs`.

## Tick systems

Two scheduler objects drive time-based hooks:

| Object | Interval | Purpose |
|---|---|---|
| `LiFxTicks` | ~32 ms | Polls Justice Hour state and fires `onJHStartCallbacks` / `onJHEndCallbacks` on transitions. |
| `LiFxDBTicks` | 5000 ms | Fires the `onTick` hook. |

Both are started from `onStart` via `LiFxTicks::setProcessTicks(1)` / `LiFxDBTicks::setProcessTicks(1)`; pass `0` to stop them.

## Utility functions

| Function | Description |
|---|---|
| `LiFx::debugEcho(%message)` | Echoes `%message` to the console only when `$LiFx::debug` is enabled. |
| `getCRC()` | Console helper: echoes the SHA-256 hash of `art.zip` (via the bundled `LiFxSHA256` package). Useful for verifying which framework build a server runs. |
| `LiFxSHA256::hashMain(%file)` | Returns the SHA-256 hash of a file's contents. |
| `LiFx::sendLiFxVersion(%client)` | Sends the framework version and the loaded-mods list (each mod's `version()`) to a client. Registered on `onSpawnCallbacks` by default. |
| `LiFx::processTombstone(%player, %tombstone)` | Resolves a death from the `chars_deathlog` table and fires the death/kill/suicide hooks (used by the `LiFxDeath` package). |

## Data export

`LiFx::packAndUpdateRecipe()`, `LiFx::packAndUpdateRecipeRequirement()`, `LiFx::packAndUpdateObjectsTypes()` and the underlying `LiFx.startPackTable(%obj)` export database tables to XML. See [Data Export](data-export.md).

## JSON

`jettisonParse`, `jettisonStringify`, `JettisonObject`, `JettisonArray` and file helpers are documented in [Jettison JSON](jettison-json.md). Hook arrays themselves are `JettisonArray` objects — that is why they expose `.Length`, `.value[%i]` and `.push()`.

## Global variables

| Global | Default | Meaning |
|---|---|---|
| `$LiFx::Version` | `"v4.3.0"` | Framework version string. |
| `$LiFx::debug` | `0` | Enables verbose `LiFx::debugEcho` output. |
| `$LiFx::createDataXMLS` | set by AutoloadConfig | Export DB tables to XML at post-init ([Data Export](data-export.md)). |
| `$LiFx::hooks::*` | — | The hook arrays ([Hooks Reference](hooks.md)). |
| `LiFx.CacheDIR` | `$Con::root` | Root directory used for cache paths. |

Configuration values consumed by the bundled gameplay features (raid protection, alignment, loot) are documented in [Configuration](configuration.md).
