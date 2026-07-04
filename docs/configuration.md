# Configuration — `mods/AutoloadConfig.cs`

The framework's server configuration lives in `mods/AutoloadConfig.cs`. It is a plain TorqueScript file executed during mod loading, so every value is a normal global you can also read from your own mods.

## Lifecycle of the file

- **First run:** the framework extracts a default `AutoloadConfig.cs` from `art.zip` into `mods/` and executes it.
- **Upgrades:** when the installed config's `$LiFx::autoLoadVersion` is older than the running framework version, the file is replaced with the new default — your previous config is preserved as `mods/AutoloadConfig.cs.bak` so you can port your changes over. Watch the console for the *"AutoloadConfig.cs has been overwritten"* warning after updating.
- **Normal runs:** the existing file is executed as-is.

Edit the file with the server **stopped**; it is read once at startup.

## Settings reference

The gameplay settings below are consumed by the utility features bundled with the autoloader (from [ServerUtility](https://github.com/LiF-x/ServerUtility)).

### Data export

| Setting | Default | Meaning |
|---|---|---|
| `$LiFx::createDataXMLS` | `true` | At post-init, export the `recipe`, `recipe_requirement` and `objects_types` tables to XML for client modpacks. See [Data Export](data-export.md). |

### Offline raid protection

Shields a guild's claim while its members are offline.

| Setting | Default | Meaning |
|---|---|---|
| `$LiFx::raidProtection::timeToProtection` | `15` | Minutes after the last member disconnects before protection kicks in. |
| `$LiFx::raidProtection::t1::Enabled` … `t4::Enabled` | `true` | Enable protection per monument tier (T1–T4). |
| `$LiFx::raidProtection::t1::Cost` … `t4::Cost` | `0` | Monument points deducted when the shield is raised, per tier. |

### Online alignment

| Setting | Default | Meaning |
|---|---|---|
| `$LiFx::AlignmentUpdateMinutes` | `1` | How often (minutes) online alignment gain is applied. |
| `$LiFx::AlignmentUpdateDelta` | `1` | Alignment points granted per interval. |

### Loot

| Setting | Default | Meaning |
|---|---|---|
| `$LiFx::loot::numDrops` | `4` | Number of loot drops. |

### Internal

| Setting | Meaning |
|---|---|
| `$LiFx::autoLoadVersion` | Version stamp of the config file. **Do not edit** — it drives the upgrade/backup mechanism described above. |

## Custom settings for your own mod

The file's header invites server owners to put *custom settings and your own mods* at the **top** of the file — above the `DO NOT ADD NEW VARIABLES BELOW THIS LINE` marker. As a mod author you can document config globals for server owners to set there, and read them from your mod:

```torquescript
// Server owner adds to the top of mods/AutoloadConfig.cs:
$ExampleMod::welcomeMessage = "Welcome, traveler!";

// Your mod reads it (with a sensible default):
function ExampleMod::onSpawn(%this, %client)
{
    %msg = ($ExampleMod::welcomeMessage $= "") ? "Welcome!" : $ExampleMod::welcomeMessage;
    %client.cmSendClientMessage(2475, %msg);
}
```

> The autoload codes documented in the file header (`-1` uninstall, `0` do nothing, `1` download only, `2` download and execute) relate to per-mod autoload behaviour used by the LiFx distribution tooling.
