![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FLiF-x%2FServerAutoloader%2Freleases%3Fper_page%3D1&query=%24%5B0%5D.name&label=ServerAutoloader&color=green)

# ServerAutoloader

The **LiFx ServerAutoloader** is the server-side mod framework for *Life is Feudal: Your Own*. It turns an unmoddable dedicated server into one that discovers and loads mods automatically, exposes lifecycle and gameplay hooks, and registers custom items and crafting recipes into the game database — so multiple mods from different authors can run side by side without editing game files.

## Features

- **Automatic mod loading** — drop a folder with a `mod.cs` into `mods/` and it loads on server start.
- **Hook system** — 20+ callbacks covering server lifecycle, player connections, spawns, deaths/kills/suicides, Justice Hour, swimming, and a 5-second tick. Mods register callbacks instead of overwriting game functions.
- **Database registration** — declare custom object types and recipes in script; the framework writes them into `sql/dump.sql` with duplicate protection and validation (including the 100% quality-influence rule).
- **Client data export** — exports `objects_types`, `recipe` and `recipe_requirement` to XML for building client modpacks.
- **Mod transparency** — players see the framework version and every loaded mod (with its version) when they spawn.
- **Bundled utilities** — [Jettison](docs/jettison-json.md) JSON library, SHA-256 hashing, and gameplay features from [ServerUtility](https://github.com/LiF-x/ServerUtility) (offline raid protection, online alignment gain, loot drops) configured via [`AutoloadConfig.cs`](docs/configuration.md).

## Documentation

**[📚 Full documentation](docs/README.md)**

| Page | What it covers |
|---|---|
| [Getting Started](docs/getting-started.md) | Mod requirements, folder layout, load sequence, full mod template |
| [Hooks Reference](docs/hooks.md) | Every callback hook, with parameters and timing |
| [API Reference](docs/api-reference.md) | All `LiFx::` functions and globals |
| [Objects & Recipes](docs/objects-and-recipes.md) | Adding custom items and crafting recipes |
| [Configuration](docs/configuration.md) | `AutoloadConfig.cs` settings |
| [Data Export](docs/data-export.md) | DB → XML export for client modpacks |
| [Jettison JSON](docs/jettison-json.md) | The bundled JSON library |

## Quick example

```torquescript
// mods/ExampleMod/mod.cs
if (!isObject(ExampleMod))
{
    new ScriptObject(ExampleMod) {};
}

package ExampleMod
{
    function ExampleMod::version(%this) { return "1.0.0"; }

    function ExampleMod::setup(%this)
    {
        LiFx::registerCallback($LiFx::hooks::onSpawnCallbacks, "onSpawn", ExampleMod);
    }

    function ExampleMod::onSpawn(%this, %client)
    {
        %client.cmSendClientMessage(2475, "Welcome to the server!");
    }
};

activatePackage(ExampleMod);
```

See [Getting Started](docs/getting-started.md) for the full walkthrough.

## Installation

Grab the latest release (`art.zip`) from [Releases](https://github.com/LiF-x/ServerAutoloader/releases) and place it in your dedicated server root. On first start the framework extracts its configuration to `mods/AutoloadConfig.cs`. Guides and troubleshooting live in the [LiFx knowledge base](https://kb.lifxmod.com/).

## Repository layout

| Path | Purpose |
|---|---|
| `main.cs` | The framework: mod loader, hook system, DB registration, data export |
| `AutoloadConfig.cs` | Default server configuration (extracted to `mods/` at runtime) |
| `jettison.cs` | JSON parser/serializer |
| `sha256.cs` | SHA-256 implementation (framework build verification) |
| `dump.sql` | Pristine game-data dump used to rebuild `sql/dump.sql` each start |
| `ServerUtility/` | Submodule: bundled gameplay features (`utility.cs`) |
| `art.bat` | Packs the release `art.zip` |

## Related projects

- [ClientAutoloader](https://github.com/LiF-x/ClientAutoloader) — the client-side counterpart
- [ServerUtility](https://github.com/LiF-x/ServerUtility) — gameplay features bundled with this framework
- [lifxmod.com](https://lifxmod.com) — project website

## License

[GNU General Public License v3](LICENSE). Publicly distributed mods built on this framework must comply with the license's source-sharing requirements.
