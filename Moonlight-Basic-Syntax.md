# Basics
Moonlight will parse after split scripts with semocolon(;) and you need to add semicolons after one expression.
One expressions means modify one recipe.

## Get Mod
Moonlight uses `@` to get any mod.
Get with "Terraria" for get Vanilla Terraria.
### Usage
```
@ModName
```
### Example
```
@Terraria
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
@Terraria:WormFood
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
recipe(@Terraria:Meowmere,
    [@Terraria:DirtBlock, @Terraria:Ruby, @Terraria:Chain*10],
    [@Terraria$WorkBenches, @Terraria$Furnaces]);

recipe(@Terraria:WoodenSword,
    [@Terraria:DirtBlock, @Terraria:Emerald, @Terraria:Chain*10],
    [@Terraria$WorkBenches, @Terraria$Furnaces]);
```

## Remove item recipe
Currently this function doesn't support filter and you will remove all recipe of item.
### Usage
```
remove(Item target)
```
### Example
```
remove(@Terraria:IronBar)
```