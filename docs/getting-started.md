# Getting Started

This page walks you through everything needed to build a server mod for *Life is Feudal: Your Own* with the LiFx ServerAutoloader.

## What the framework does

The vanilla LiF:YO server has no mod support: server scripts are monolithic and any customization means editing game files that break on every update. The ServerAutoloader replaces the server's script entry points with a hook-based framework:

- On startup it scans `mods/` and executes every mod it finds.
- Mods register callbacks on **hooks** — named events such as *player spawned*, *player died*, or *server started* — instead of overwriting game functions.
- Custom items and crafting recipes registered by mods are written into the game database automatically.
- Loaded mods and their versions are reported to every player when they spawn.

Because mods only *register* themselves, multiple mods from different authors can coexist on one server without touching each other's code.

## Requirements for a valid mod

Your mod must satisfy all of the following:

1. **GPL v3 compliance** — the framework is GPL v3; publicly distributed mods must comply with the license's sharing requirements.
2. **A unique package** — your mod's code lives in a TorqueScript `package` with a name no other mod uses.
3. **A `mod.cs` entry point** — the framework only discovers files named `mod.cs`, one directory deep inside `mods/` (compiled `mod.cs.dso` is also supported).
4. **A named `ScriptObject` matching your package** with:
   - a **`setup` function** *(required since 3.0.0)* — called once after all mods are loaded; register your hooks here.
   - a **`version` function** — returns your mod's version string, shown to players on spawn.

> **Deprecated:** manually registering your setup function to `$LiFx::hooks::mods` was the pre-3.0.0 mechanism. Since 4.x the framework's `activatePackage()` override does this automatically when your package's ScriptObject has a `setup` method.

## Folder layout

```
<server root>/
├── art.zip              ← the ServerAutoloader itself
├── mods/
│   ├── AutoloadConfig.cs   ← framework configuration (auto-extracted, see Configuration docs)
│   └── ExampleMod/
│       └── mod.cs          ← your mod's entry point (required name)
└── sql/
    └── dump.sql            ← rebuilt on every start; mods append their objects/recipes
```

Your mod may contain any number of additional script files — `exec()` them from your `mod.cs`.

## A complete mod template

```torquescript
// mods/ExampleMod/mod.cs

// The ScriptObject must have the same name as the package.
if (!isObject(ExampleMod))
{
    new ScriptObject(ExampleMod) {};
}

package ExampleMod
{
    // REQUIRED — reported to players when they spawn.
    function ExampleMod::version(%this)
    {
        return "1.0.0";
    }

    // REQUIRED — called once, after every mod has been loaded.
    // Register all your hooks here.
    function ExampleMod::setup(%this)
    {
        LiFx::registerCallback($LiFx::hooks::onSpawnCallbacks, "onSpawn", ExampleMod);
        LiFx::registerCallback($LiFx::hooks::onTick,           "onTick",  ExampleMod);
    }

    // Hook handlers registered with an object receive %this first,
    // then the hook's own arguments.
    function ExampleMod::onSpawn(%this, %client)
    {
        %client.cmSendClientMessage(2475, "Welcome to the server!");
    }

    function ExampleMod::onTick(%this)
    {
        // Runs every 5 seconds.
    }
};

activatePackage(ExampleMod);
```

That's the whole mod. Drop the folder into `mods/`, restart the server, and players will see `ExampleMod v1.0.0` in the loaded-mods list when they spawn.

### Registering plain functions

You can also register a global function instead of an object method:

```torquescript
function exampleGlobalSpawnHandler(%client)
{
    echo("Player spawned:" SPC %client);
}

// Inside setup():
LiFx::registerCallback($LiFx::hooks::onSpawnCallbacks, "exampleGlobalSpawnHandler");
```

Object-method registration is recommended — it keeps your code namespaced and avoids collisions with other mods.

## The load sequence

Understanding *when* things happen helps you pick the right hook:

1. **Server starts** — the framework prints its banner and calls `loadMods()`.
2. **`sql/dump.sql` is rebuilt** from a pristine copy (`art/dump.sql`), so object/recipe registrations from previous runs never accumulate.
3. **Every `mods/*/mod.cs` is executed.** At this point your file-scope code runs and `activatePackage()` queues your `setup`.
4. **`mods/AutoloadConfig.cs`** is extracted (first run / version upgrade) and executed. See [Configuration](configuration.md).
5. **All `setup` functions run** (the `mods` hook). Register callbacks, [objects and recipes](objects-and-recipes.md) here.
6. **Server initialization continues** — database interfaces come up (`onInitServerDBChangesCallbacks`), then init finishes (`onInitServerCallbacks`).
7. **`onStart`** fires `onStartCallbacks` and starts the tick systems.
8. **`onPostInit`** fires `onPostInitCallbacks`; if `$LiFx::createDataXMLS` is enabled, database tables are [exported to XML](data-export.md).
9. From here on, gameplay hooks fire as events happen: connects, spawns, deaths, Justice Hour, the 5-second `onTick`, and so on. See the [Hooks Reference](hooks.md).

## Debugging

Set `$LiFx::debug = 1;` (e.g. from the console or your mod during development) to make the framework echo detailed information about callback registration and execution. Use `LiFx::debugEcho("message");` in your own code for output that respects the same switch.

## Next steps

- Browse the full [Hooks Reference](hooks.md) to see every event you can attach to.
- Add custom items and crafting recipes: [Objects & Recipes](objects-and-recipes.md).
- Look through the [API Reference](api-reference.md) for helper functions.
