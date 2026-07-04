# ServerAutoloader Documentation

Welcome to the LiFx **ServerAutoloader** documentation. The ServerAutoloader is the server-side mod framework for *Life is Feudal: Your Own* — it discovers and loads mods, exposes lifecycle hooks, and handles database registration of custom objects and recipes.

## Where to start

If you have never written a LiFx mod before, read the pages in this order:

1. **[Getting Started](getting-started.md)** — what a mod looks like, the required files and functions, and a complete working template.
2. **[Hooks Reference](hooks.md)** — every callback hook the framework fires, with parameters and timing.
3. **[Objects & Recipes](objects-and-recipes.md)** — how to add custom items and crafting recipes to the game database.

## All pages

| Page | What it covers |
|---|---|
| [Getting Started](getting-started.md) | Mod requirements, folder layout, load sequence, full mod template |
| [Hooks Reference](hooks.md) | All `$LiFx::hooks::*` callbacks: when they fire and what arguments they receive |
| [API Reference](api-reference.md) | Every public `LiFx::` function, the tick systems, and global variables |
| [Objects & Recipes](objects-and-recipes.md) | `ObjectsTypes`, `Recipes` and `RecipeRequirements` field reference and registration |
| [Configuration](configuration.md) | The `mods/AutoloadConfig.cs` server configuration file |
| [Data Export](data-export.md) | Exporting database tables to XML for client modpacks |
| [Jettison JSON](jettison-json.md) | The bundled JSON parse/serialize library |

## Related resources

- [LiFx website & docs](https://lifxmod.com)
- [LiFx knowledge base](https://kb.lifxmod.com/)
- [ClientAutoloader](https://github.com/LiF-x/ClientAutoloader) — the client-side counterpart of this framework
- [ServerUtility](https://github.com/LiF-x/ServerUtility) — gameplay features (raid protection, alignment, loot) shipped with the autoloader as `utility.cs`

## License

The ServerAutoloader is licensed under the **GNU General Public License v3**. Mods that build on it and are distributed publicly must comply with the license's source-sharing requirements.
