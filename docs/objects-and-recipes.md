# Objects & Recipes

The ServerAutoloader lets mods add **object types** (items, containers, tools, devices, …) and **crafting recipes** to the game database without hand-editing SQL.

## How it works

On every server start the framework copies a pristine `art/dump.sql` to `sql/dump.sql` (with auto-increment disabled so explicit IDs are honored). When your mod registers an object or recipe during `setup`, the framework appends the corresponding `INSERT` statement to `sql/dump.sql` — skipping it if the exact statement is already present. The server then imports that file, so your custom content exists in the database every run without accumulating duplicates.

Register objects and recipes from your **`setup` function** so they are written before the database import.

## Object types

Create a `ScriptObject` with `class = ObjectsTypes;`, set its fields, and pass it to `LiFx::registerObjectsTypes()`:

```torquescript
function ExampleMod::setup(%this)
{
    %object = new ScriptObject()
    {
        class = ObjectsTypes;
        ID = 3001;                    // unique — pick an ID range no other mod uses
        ParentID = 2;                 // parent type in the objects_types hierarchy
        ObjectName = "Iron Trinket";
        isContainer = 0;
        IsMovableObject = 1;
        IsUnmovableObject = 0;
        IsTool = 0;
        IsDevice = 0;
        IsDoor = 0;
        IsPremium = 0;
        MaxContSize = 0;
        Length = 1;
        MaxStackSize = 10;
        UnitWeight = 20;
        BackgrndImage = "";
        WorkAreaTop = 0;
        WorkAreaLeft = 0;
        WorkAreaWidth = 0;
        WorkAreaHeight = 0;
        BtnCloseTop = 0;
        BtnCloseLeft = 0;
        FaceImage = "art\\images\\icons\\iron_trinket";
        Description = "A small iron trinket.";
        BasePrice = 5;
        OwnerTimeout = 0;
        AllowExportFromRed = 0;
        AllowExportFromGreen = 0;
    };
    LiFx::registerObjectsTypes(%object, ExampleMod);
}
```

### Field reference

| Field | Type | Meaning |
|---|---|---|
| `ID` | int | Unique object type ID. **Required.** Choose IDs well above the vanilla range and document your mod's range to avoid collisions with other mods. |
| `ParentID` | int | ID of the parent object type (the game's type hierarchy). |
| `ObjectName` | string | Internal/display name. |
| `isContainer` | 0/1 | Object can hold other objects. |
| `IsMovableObject` | 0/1 | Can be carried/moved. |
| `IsUnmovableObject` | 0/1 | Placed/static object. |
| `IsTool` | 0/1 | Usable as a tool. |
| `IsDevice` | 0/1 | Crafting device (workbench-like). |
| `IsDoor` | 0/1 | Behaves as a door. |
| `IsPremium` | 0/1 | Premium-flagged object. |
| `MaxContSize` | int | Container capacity (weight units), for containers. |
| `Length` | int | Inventory slot length. |
| `MaxStackSize` | int | Maximum stack size (0 = not stackable). |
| `UnitWeight` | int | Weight per unit. |
| `BackgrndImage` | string | Container window background image path. |
| `WorkAreaTop` / `WorkAreaLeft` / `WorkAreaWidth` / `WorkAreaHeight` | int | Container window work area geometry. |
| `BtnCloseTop` / `BtnCloseLeft` | int | Container window close-button position. |
| `FaceImage` | string | Inventory icon path. |
| `Description` | string | Item description shown in tooltips. |
| `BasePrice` | int | Base trade value. |
| `OwnerTimeout` | int | Ownership timeout. |
| `AllowExportFromRed` / `AllowExportFromGreen` | 0/1 | Trading-post export permissions. |

> **Tip:** the easiest way to find sensible values is to look at a similar vanilla object in `dump.sql` and copy its row as a starting point.

## Recipes

A recipe is a `ScriptObject` with `class = Recipes;` plus a `Requirements` array of material requirements:

```torquescript
function ExampleMod::setup(%this)
{
    %recipe = new ScriptObject()
    {
        class = Recipes;
        RecipeName = "Iron Trinket";
        Description = "Forge a small iron trinket.";
        StartingToolsID = 34;         // object type ID of the required tool
        SkillTypeID = 113;            // which skill crafts this
        SkillLvl = 30;                // minimum skill level
        ResultObjectTypeID = 3001;    // what the recipe produces
        SkillDepends = 50;            // % of result quality from skill
        Quantity = 1;                 // how many are produced
        Autorepeat = 0;
        IsBlueprint = 0;
        ImagePath = "";
        Requirements = JettisonArray("");
    };

    // LiFx::RecipeRequirement(MaterialObjectTypeID, Quality, Influence, Quantity, IsRegionItemRequired)
    %recipe.Requirements.push("object", LiFx::RecipeRequirement(217, 0, 40, 2, 0)); // 2x iron ingot
    %recipe.Requirements.push("object", LiFx::RecipeRequirement(129, 0, 10, 1, 0)); // 1x flux

    LiFx::registerRecipe(%recipe, ExampleMod);
}
```

### Recipe fields

| Field | Meaning |
|---|---|
| `RecipeName` | Display name of the recipe. |
| `Description` | Recipe description. |
| `StartingToolsID` | Object type ID of the tool/device needed to start crafting. |
| `SkillTypeID` | Skill used (see the `skill_type` table). |
| `SkillLvl` | Minimum skill level required. |
| `ResultObjectTypeID` | Object type ID of the crafted result. |
| `SkillDepends` | How much (in %) the crafter's skill influences result quality. |
| `Quantity` | Number of result items produced. |
| `Autorepeat` | 0/1 — crafting repeats automatically. |
| `IsBlueprint` | 0/1 — recipe is a building blueprint. |
| `ImagePath` | Recipe image path. |
| `Requirements` | `JettisonArray` of requirement objects (below). |

### Requirement fields

Created with `LiFx::RecipeRequirement(...)`, in parameter order:

| Field | Meaning |
|---|---|
| `MaterialObjectTypeID` | Object type ID of the required material. |
| `Quality` | Minimum material quality (0 = any). |
| `Influence` | How much (in %) this material's quality influences result quality. |
| `Quantity` | Amount of the material consumed. |
| `IsRegionItemRequired` | 0/1 — material must come from the local region. |

### The 100% influence rule

**`SkillDepends` plus the `Influence` of every requirement must add up to exactly 100.** In the example above: 50 (skill) + 40 (ingots) + 10 (flux) = 100. If the total is anything else, the framework logs an error naming your mod and recipe and **stops the server** — this is deliberate, so misconfigured recipes are caught immediately instead of corrupting quality calculations.

> **Note:** `registerRecipe` deletes the recipe object and its requirements once they are written, so don't reuse the objects afterwards.

## Choosing IDs

Object type IDs are global across the whole server. To keep mods compatible:

- Never reuse vanilla IDs (see `dump.sql` for the vanilla range).
- Pick a distinctive high range for your mod (e.g. `41000–41999`) and publish it in your mod's README so other authors can avoid it.
- Recipe IDs are auto-assigned (`NULL` in the insert), so only object type IDs need coordination.
