# Java Edition, 26.4.1 on January 2, 2027

## Their version decides the numbers

| Game | Data pack | Resource pack | Java |
| --- | --- | --- | --- |
| 1.20.1 | 15 | 15 | 17 |
| 1.21.1 | 48 | 34 | 21 |
| 1.21.4 | 61 | 46 | 21 |
| 1.21.11 | 94.1 | 75 | 21 |
| 26.1 | 101.1 | 84 | 25 |
| 26.2 | 107.1 | 88 | 25 |
| 26.3 | 121 | 97.1 | 25 |
| 26.4 | 129 | 104 | 25 |

The change log of every version on minecraft.net names both numbers. From 1.21.9 on write `{"pack":{"description":"Ruby","min_format":129,"max_format":129}}`, in a resource pack 104, and 94.1 as `[94,1]`. Before, `pack_format` with one number.

## Data pack

- Place: `saves/<world>/datapacks/ruby/`, on a server `<world>/datapacks/`. Inside: `pack.mcmeta` and `data/ruby/...`.
- Folders are singular since 1.21: `function`, `recipe`, `loot_table`, `advancement`, `predicate`, `tags/function`, `tags/item`. Before, all of these had an s. Others: `damage_type`, `enchantment`, `dimension`, `worldgen/biome`.
- `/reload` reads functions, recipes, loot tables, advancements, predicates and tags. **Since 26.3 one broken recipe, loot table, advancement or predicate stops the whole reload, for every pack.** The other folders need leaving the world and opening it again, mark it as experimental and don't work on a Realm.
- Functions for every tick are listed in `data/minecraft/tags/function/tick.json`, those for the start in `load.json`: `{"values":["ruby:tick"]}`.
- It can't make a new block, item or mob ID. It dresses up an item: `/give @s iron_pickaxe[item_name="Ruby Pickaxe",item_model="ruby:ruby_pickaxe",max_damage=800,custom_data={ruby:true}]`. In a recipe the same goes into `"result":{"id":"minecraft:iron_pickaxe","components":{...}}`.
- Since 1.21.5 names stand in plain quotes, before only as JSON text. `enchantments={sharpness:5}` has no `levels` inside, `attribute_modifiers=[...]` no `modifiers`. That list sets the damage, `tool` the mining speed; each replaces the old one whole.

## Renamed in 2026: check every file you write

- **Loot tables (26.3):** `conditions` is `condition` and holds one; several go into `{"type":"minecraft:all_of","terms":[...]}`. `functions` is `modifier`. In each of them the key `function` is `type`. An old `conditions` or `functions` is skipped without a message: the rare diamond drops every time. A pool today: `{"rolls":1,"condition":{"type":"minecraft:random_chance","chance":0.05},"entries":[{"type":"minecraft:item","name":"minecraft:diamond"}]}`.
- **Advancements** keep `conditions`. With `condition` they fire every time.
- **Predicates (26.3):** the key `condition` is `type`. `block_state_property` is `match_block`. `reference` is gone, write the ID itself.
- **Entity predicates (26.2):** `type` is `minecraft:entity_type`; the player part stands under `minecraft:type_specific/player`. Unknown keys are refused.
- **Recipes (26.3):** `cookingtime` is required, 200 also in the smoker and blast furnace. Potions are recipes of type `minecraft:brewing`.
- **World (26.3):** `worldgen/configured_feature` is `worldgen/feature`, without `config`. The mobs of a biome moved to its attribute `minecraft:gameplay/natural_mob_spawns`. Block states use `id` and `properties`.
- **Game rules (1.21.11):** `keep_inventory`, not `keepInventory`.

## Resource pack

Place: `resourcepacks` in the game folder, switched on in the options; F3 and T load it again. To change a picture, put yours at the same path: `assets/minecraft/textures/item/...`. A new look needs 3 files (since 1.21.4): `assets/ruby/items/ruby_pickaxe.json` with `{"model":{"type":"minecraft:model","model":"ruby:item/ruby_pickaxe"}}`, `models/item/ruby_pickaxe.json` with `"parent":"minecraft:item/handheld"` and `layer0`, and the picture in `textures/item`. Models are boxes between -16 and 32.

## Mod

- **Loader:** the one their other mods use, else Fabric. NeoForge was still beta for 26.4.1, stable for 26.3.
- **Start** from the Fabric Template Mod Generator or NeoForge's Mod Generator with their version chosen, never with a `build.gradle` from memory. IntelliJ IDEA opens it.
- **Since 26.1** the game has readable names, Mojang's. No `mappings` line; Fabric's plugin is `net.fabricmc.fabric-loom`, and `implementation` replaces `modImplementation`. No mod built for 1.21.11 or older runs there.
- **Gradle tasks:** `runClient` starts the game with the mod, `build` puts the `.jar` into `build/libs`. Data generation: `runDatagen` in Fabric, the `Data` run in NeoForge.
- **Fabric item:** `Registry.register(BuiltInRegistries.ITEM, key, new Item(new Item.Properties().setId(key)))`, called from `onInitialize`. Without `setId` it crashes.
- **NeoForge:** `DeferredRegister.createItems(MODID)`, `ITEMS.registerSimpleItem("ruby")`, `BLOCKS.registerSimpleBlock("ruby_ore", p -> p.strength(3f).requiresCorrectToolForDrops())`, and `register(modEventBus)` for each.
- **A block needs** block, block item, creative tab, `blockstates`, `models/block`, `items`, texture, `lang/en_us.json`, `loot_table/blocks`, and the tags `minecraft:mineable/pickaxe` and `minecraft:needs_iron_tool`.
- **Ore in the ground:** `worldgen/feature` of type `minecraft:ore`, `worldgen/placed_feature`, then `BiomeModifications.addFeature` in Fabric, or in NeoForge a file in `neoforge/biome_modifier` of type `neoforge:add_features`.
- **Newer names:** `Identifier` for `ResourceLocation` (1.21.11), Fabric's `CreativeModeTabEvents` for `ItemGroupEvents` (26.1), `EntityTypes.PIG` for `EntityType.PIG` (26.2), `BlockSoundSets` for `SoundType` (26.4), `new Item.Properties().pickaxe(material, 1f, -2.8f)` for the pickaxe class. Fuel is an item component (26.3). Commands want `StringArgument` (26.4); with Brigadier's own types the world crashes.

## Server plugin (Paper)

`compileOnly("io.papermc.paper:paper-api:26.4.1.build.+")` from Paper's repository, Java 25, still beta for 26.4.1. `plugin.yml` with `name`, `version`, `main` and `api-version: '26.4.1'`. The `.jar` goes into `plugins`, then restart the server.
