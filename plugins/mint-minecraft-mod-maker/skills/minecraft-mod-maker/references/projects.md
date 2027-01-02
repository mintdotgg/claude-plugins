# Ten things people want

20 ticks are a second, 16 pixels a block.

## 1. A new ore and its tools
- **Way:** tools alone are a data pack and a resource pack in Java. An ore is a block of its own: a mod in Java, an add-on in Bedrock.
- **First** the gem and one tool with its recipe, then the block, last the ore in the ground.
- **Numbers:** iron pickaxe 250 uses, speed 6, damage 4; diamond 1,561, 8, 5. Between them: 800, 7, 4.5. Common like iron: 10 veins of size 9 in a chunk, most around y 16. Rare like diamond: 7 of size 4, the deeper the more.
- **Goes wrong:** nobody finds it. Ore only comes in chunks nobody has visited yet. In a cave `/place feature ruby:ruby_ore ~ ~-2 ~` puts a vein under you, in Bedrock `ruby:ruby_ore_feature`.

## 2. A mob
- **Way:** a shape of its own is an add-on in Bedrock, a mod in Java, with a model from Blockbench. Often a dressed-up mob is enough, in Java one command:
  `/summon husk ~ ~ ~ {CustomName:"Dust King",Tags:["king"],attributes:[{id:"minecraft:scale",base:1.6},{id:"minecraft:max_health",base:60}],Health:60f,equipment:{mainhand:{id:"minecraft:golden_sword"}},PersistenceRequired:true}`
- **First** it stands there, then it walks, then it does its one thing. Drops and spawning last.
- **Numbers:** a zombie has 20 health and hits for 3.
- **Goes wrong:** in Bedrock it stands still without `minecraft:movement`, `minecraft:movement.basic`, `minecraft:navigation.walk` and a `minecraft:behavior...`, and falls through the ground without `minecraft:physics`. In Java no monster can be summoned on Peaceful.

## 3. A boss fight
- **Way:** in Java a data pack, the mob from number 2 and functions. In Bedrock an add-on: `minecraft:boss` makes the bar, component groups the phases.
- **First** the arena, 25 blocks wide, and one attack that one can see coming.
- **Parts:** 3 phases, at 66 and 33 percent a new attack. Sound and particles a full second before every hard hit. The bar in Java: `bossbar add`, `bossbar set` its `max` and `players`, and in every tick `execute store result bossbar ruby:king value run data get entity @n[tag=king] Health`.
- **Numbers:** 200 health for one player with an iron sword, about 35 hits, and 100 more for each friend. In Java 1,024 is the most. 3 to 5 minutes.
- **Goes wrong:** the bar stays. Remove it with the reward, and when all players are dead.

## 4. A magic staff
- **Java, data pack (since 1.21.2):** a blaze rod with `custom_data={staff:true}` and `consumable={consume_seconds:100000,animation:"none",has_consume_particles:false}`. The advancement `cast` notices the right click: `{"criteria":{"use":{"trigger":"minecraft:using_item","conditions":{"item":{"predicates":{"minecraft:custom_data":{"staff":true}}}}}},"rewards":{"function":"ruby:cast"}}`. The function takes it away again (`advancement revoke @s only ruby:cast`), stops while the score `cool` is above 0, else sets it to 20 and does the magic. `load` creates the score, `tick` counts it down.
- **A ray** starts at the eyes, not at the feet: `execute anchored eyes positioned ^ ^ ^ run function ruby:ray`. That function looks for a target, else it moves on, up to 20 blocks: `execute if entity @s[distance=..20] positioned ^ ^ ^0.5 run function ruby:ray`.
- **Bedrock:** an item with `onUse` (`bedrock.md`). **Mod:** a class with `use`.
- **Numbers:** 6 damage like an iron sword, 1 second of cooldown, 10 to 30 for something big.
- **Goes wrong:** without the cooldown it fires 20 times a second.

## 5. A minigame on a server
- **Way:** one arena for friends is a data pack or a script. Several arenas and ranks are a Paper plugin. Menus work without one: `/dialog show` in Java, `ActionFormData` in Bedrock.
- **First** one rule, two players, one winner: the floor breaks away under you.
- **Parts:** one value that says waiting, countdown, running or end; a tag for everybody who plays; a copy of the arena below, which `/clone` brings back.
- **Numbers:** from 2 players on, countdown 10 seconds, a round of 3 to 5 minutes. Check once a second.
- **Goes wrong:** somebody leaves and the round never ends. Count who is still in it each time.

## 6. A recipe or other loot
- **Way:** data pack or behavior pack, one file.
- **Other loot from a zombie:** the same path, `data/minecraft/loot_table/entities/zombie.json`. Your file replaces the whole table, so keep the old pools and add one.
- **Goes wrong:** an ingredient knows only the ID. If the ruby is a renamed amethyst shard, every amethyst shard works.

## 7. A dimension or biome
- **Java, data pack:** `dimension/sky.json` with the type `minecraft:overworld` and a generator. First `minecraft:flat`, then `minecraft:noise` with the settings `minecraft:floating_islands` and your own biome.
- **Bedrock:** empty space that you fill with structures.
- **Get there** in creative mode: `/execute in ruby:sky run tp @s 0 100 0`. A portal is a second project.
- **Goes wrong:** `/reload` doesn't bring it, opening the world again does.

## 8. Furniture
- **To sit down,** nothing has to be made: since 26.3, in Bedrock 26.50, the game has cushions. One on a slab is a chair.
- **Bedrock:** a block with its own geometry, no script. **Java:** a mod with a block model. Without one, an `item_display` with your `item_model` and a `barrier` in its place.
- **First** a table of 5 boxes, 16 pixels high, with the game's oak planks. A seat is 8 high.
- **Goes wrong:** one bumps into a full cube: `minecraft:collision_box`, in Java `getShape`. Java shows holes in the floor: `noOcclusion()`.

## 9. Something that annoys them
- **First** look for a switch, `/gamerule keep_inventory true` in Java, `keepinventory` in Bedrock. Then for a good mod that does it already.
- Recipes and drops are a data pack. Zoom, map and keys are a Java mod on their own computer.

## 10. A skin or a texture
- A skin is a picture of 64 x 64 pixels, chosen in the Minecraft Launcher or in Bedrock's Dressing Room.
- A texture is a resource pack with one picture of the same name, path and size.
