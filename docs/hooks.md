# Hooks Reference

Hooks are the heart of the ServerAutoloader. Each hook is a named array of callbacks (`$LiFx::hooks::<name>`) that the framework fires at a specific point in the server lifecycle or in response to a game event.

## Registering a callback

```torquescript
// As an object method (recommended — see Getting Started):
LiFx::registerCallback($LiFx::hooks::onSpawnCallbacks, "onSpawn", ExampleMod);

// As a global function:
LiFx::registerCallback($LiFx::hooks::onSpawnCallbacks, "myGlobalFunction");
```

Registration is idempotent — registering the same function twice adds it only once. Object-method callbacks receive `%this` (the object) as their first parameter, followed by the hook's arguments listed below. Callbacks may receive up to five arguments.

## Lifecycle hooks

These fire once per server run, in roughly this order:

| Hook | Fires | Arguments |
|---|---|---|
| `mods` | After all `mod.cs` files are executed. This is your `setup` function — registered automatically by `activatePackage()`. | — |
| `onInitServerDBChangesCallbacks` | During server init, right after the database interfaces (`dbi`, `dbiInventory`, `dbiGuilds`, …) are initialized. Earliest point for DB work. | — |
| `onInitServerCallbacks` | At the very end of server initialization. | — |
| `onStartCallbacks` | From `onStart`, after the engine's own start logic. The tick systems start right after this. | — |
| `onPostInitCallbacks` | From `onPostInit`, after the engine post-initialization. Use this to register console/chat commands (e.g. BasilMod commands). | — |
| `preServerCreatedCallbacks` | Immediately before the world is created (`onServerCreated`). | — |
| `onServerCreatedCallbacks` | Immediately after the world is created. | — |
| `onDestroyServerCallbacks` | At the start of server shutdown (`destroyServer`), before connections are closed and the world is destroyed. Last chance to persist state. | — |

## Player connection hooks

| Hook | Fires | Arguments |
|---|---|---|
| `onPreConnectRequestCallbacks` | Before the engine processes a connection request. | `%client, %netAddress, %name` |
| `onConnectRequestCallbacks` | When a connection request is processed. | `%client, %netAddress, %name` |
| `onPostConnectRoutineCallbacks` | During the post-connect routine, before the engine's own handling. | `%client` |
| `onConnectCallbacks` | When the client has fully entered the game (`onClientEnterGame`). | `%client` |
| `onSpawnCallbacks` | Every time a player (re)spawns, after the engine spawn logic. | `%client` |
| `onDisconnectCallbacks` | When a client leaves the game, before the engine's own handling. | `%client` |

## Death & kill hooks

Death information arrives through two paths, and the same hooks are used by both — write your handlers accordingly.

**Path 1 — engine death event** (`GameConnection::onDeath`):

| Hook | Arguments |
|---|---|
| `onDeathCallbacks` | `%sourceObject, %sourceClient, %damageType, %damLoc` |
| `onKillCallbacks` | `%sourceClient, %sourceObject, %damageType, %damLoc` |

**Path 2 — tombstone processing** (the `LiFxDeath` package detects a tombstone appearing next to a player and resolves the death from the `chars_deathlog` database table):

| Hook | Fires | Arguments |
|---|---|---|
| `onDeathCallbacks` | Character died to someone/something else. | `%charID, %isKnockout, %tombstoneID` |
| `onKillCallbacks` | Another character caused the death (only when the killer ID is a real character). | `%victimCharID, %killerCharID, %isKnockout, %tombstoneID` |
| `onSuicideCallbacks` | Character died to themselves (`CharID == KillerID` in the death log). | `%charID, %isKnockout, %tombstoneID` |

`%isKnockout` distinguishes knockouts from true deaths; `%tombstoneID` is the tombstone object.

## Justice Hour hooks

The framework polls the Justice Hour state continuously (`LiFxTicks`) and fires on transitions:

| Hook | Fires | Arguments |
|---|---|---|
| `onJHStartCallbacks` | Justice Hour just became active. | — |
| `onJHEndCallbacks` | Justice Hour just ended. | — |

## Miscellaneous hooks

| Hook | Fires | Arguments |
|---|---|---|
| `onTick` | Every **5 seconds** (`LiFxDBTicks`). Good for periodic checks; keep the work light — every mod shares this tick. | — |
| `onStartSwimCallbacks` | A player starts swimming. | `%playerData, %player` |
| `onStopSwimCallbacks` | A player stops swimming. | `%playerData, %player` |

## Example: putting it together

```torquescript
function ExampleMod::setup(%this)
{
    LiFx::registerCallback($LiFx::hooks::onConnectCallbacks, "onConnect",  ExampleMod);
    LiFx::registerCallback($LiFx::hooks::onKillCallbacks,    "onKill",     ExampleMod);
    LiFx::registerCallback($LiFx::hooks::onJHStartCallbacks, "onJHStart",  ExampleMod);
}

function ExampleMod::onConnect(%this, %client)
{
    echo("Client connected:" SPC %client.getCharacterId());
}

function ExampleMod::onKill(%this, %victim, %killer, %isKnockout, %tombstone)
{
    // Tombstone-path arguments shown; the engine path delivers
    // (%sourceClient, %sourceObject, %damageType, %damLoc) instead.
    echo("Kill event:" SPC %victim SPC "by" SPC %killer);
}

function ExampleMod::onJHStart(%this)
{
    echo("Justice Hour has begun!");
}
```
