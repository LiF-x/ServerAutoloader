# Data Export (DB → XML)

When `$LiFx::createDataXMLS` is enabled (the default in `AutoloadConfig.cs`), the framework exports the game-data tables to XML right after server post-initialization. These XML files are what the **client** needs so that custom items and recipes registered by server mods render correctly (names, icons, tooltips, crafting windows) — they are the bridge between your server mods and the client modpack.

## What gets exported

| Table | Output file |
|---|---|
| `recipe` | `LiFx/dbexport/data/recipe.xml` |
| `recipe_requirement` | `LiFx/dbexport/data/recipe_requirement.xml` |
| `objects_types` | `LiFx/dbexport/data/objects_types.xml` |

Paths are relative to the server root. The export runs once per start, during `onPostInit` — after all mods have registered their objects and recipes, so the files always reflect the live database including modded content.

## File format

Each file is a simple table dump:

```xml
<?xml version="1.0" encoding="utf-8"?>
<table name="objects_types">
	<row>
		<ID>3001</ID>
		<Name>Iron Trinket</Name>
		<Description>A small iron trinket.</Description>
		<!-- ... one element per exported column ... -->
	</row>
	<!-- ... one <row> per record ... -->
</table>
```

`NULL` database values in `objects_types` are written as self-closing elements with `isnull="true"`.

## Using the export in a client modpack

1. Enable `$LiFx::createDataXMLS` and start the server once so the files are generated.
2. Collect the XML files from `LiFx/dbexport/data/`.
3. Ship them in your client modpack as the game's `data/` XML files so clients know about your custom objects and recipes.

## Advanced: exporting other tables

The export is built on a small generic engine you can reuse from a mod:

```torquescript
%export = new ScriptObject()
{
    class = LiFxTablePackage;
};
%export.destination = "data/skill_type.xml";  // written under LiFx/dbexport/
%export.Table = "skill_type";
%export.addTableField("ID");
%export.addTableField("Name");
%export.addTableField("GroupID", 1);  // second arg: wrap in IFNULL(field, 0)
LiFx.startPackTable(%export);
```

`addTableField(%field, %ifnull)` adds a column to the export; pass a truthy second argument to substitute `0` for `NULL` values. Setting `%export.relaceNulls = 1;` instead emits `isnull="true"` elements for `NULL`s. The query runs asynchronously through the server's database interface and the object cleans itself up when done.
