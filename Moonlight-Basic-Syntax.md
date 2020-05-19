# Basics
Moonlight will parse after split scripts with semocolon(;) and you need to add semicolons after one expression.
One expressions means modify one recipe.

## Get Mod
Moonlight uses `@` to get any mod.
Get with "Vanilla" for get Vanilla Terraria.
### Usage
```
@ModName
```
### Example
```
@Vanilla
@CalamityMod
@FargowiltasSouls
```

## Get Item / Tiles from Mod
Get item, tiles requires mod first.
If mod is exist, use `:` for get item, `$` for tile.
You can multiple items by `*Int`.
### Usage
```
@ModName:Item
@ModName$Tile
```
### Example
```
@Vanilla:WormFood
@CalamityMod:MirrorBlade*3
@MagicStorage$StorageHeart
```

## Add new Recipe
You can create new recipe with add recipe object on script. You don't need to add register, any mods, etc.
### Usage
```
recipe(Item result, Item[] ingredients, Tile[] requirements)
```
### Example
```
recipe(@Vanilla:Meowmere,
    [@Vanilla:DirtBlock, @Vanilla:Ruby, @Vanilla:Chain*10],
    [@Vanilla$WorkBenches, @Vanilla$Furnaces]);

recipe(@Vanilla:WoodenSword,
    [@Vanilla:DirtBlock, @Vanilla:Emerald, @Vanilla:Chain*10],
    [@Vanilla$WorkBenches, @Vanilla$Furnaces]);
```

## Remove item recipe
Currently this function doesn't support filter and you will remove all recipe of item.
### Usage
```
remove(Item target)
```
### Example
```
remove(@Vanilla:IronBar)
```