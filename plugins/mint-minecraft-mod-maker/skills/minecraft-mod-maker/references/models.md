# Models by theme

Free CC0 models by Kenney, Quaternius, Poly Haven and others, made by people, low-poly and light. Every name below is also the name of its file. The copy to import has its real size in meters and stands on the ground: on mint.gg, path `paper-files/dec3512/<name>.glb`; the same path with `.json` names its size, parts and animations. Many also open in the chat with `show_free_3d_model`; if it says not found, give the user the path instead. `search_free_3d_models` finds hundreds more, with one or two plain words.

After each name its height in meters. **Bold** ones have animations of their own (walk, run, idle and more). In Minecraft these animations don't come along.

**A `.glb` cannot be used as a block or a mob in Minecraft directly.** The game reads only models made of boxes, in its own JSON format. Say so, and offer what works:

- **A building of blocks:** on mint.gg the free page `3d-model-to-minecraft` turns a `.glb` into one made of full blocks, at most 128 along the longest side; begin with 48. Small details are lost. For Java it saves a data pack (`.zip`), `.litematic`, `.schem`, `.nbt` and `.mcfunction`, for Bedrock `.mcpack` and `.mcstructure`. The data pack and the `.mcpack` need no mod: add them to a world with commands on, and one command puts the building beside the player. For work in Blockbench it also saves `.bbmodel` and a Java block model as `.json`.
- **An item to hold or wear:** the free page `minecraft-custom-item-maker` rebuilds the model from small boxes. It saves a resource pack for Java with its `/give` command, and an `.mcaddon` for Bedrock, where it becomes a block to place.
- **A block in a NeoForge mod:** save the model in Blender as `.obj` with its `.mtl`, both into `models/block`. The block model is then `{"loader":"neoforge:obj","model":"ruby:models/block/chair.obj","flip_v":true,"textures":{"texture0":"ruby:block/chair","particle":"ruby:block/chair"}}`, and in the `.mtl` the picture is called `#texture0`. Without `flip_v` Blender's picture is upside down. Fabric doesn't have this by itself.
- **A mob, or furniture anywhere else:** build it again in Blockbench from 5 to 40 boxes, with the model beside it for the shape.

A block is a meter, so each height below is also the height in blocks at life size. What is lower than 10 has to be built larger, or nothing of its shape is left.

**Buildings and statues for blocks:** medieval-castle-fortress 25.0, wizard-tower 9.0, medieval-inn 9.1, half-timbered-house 8.8, old-windmill 14.0, church 13.0, pyramid 51.7, stone-fort-tower 12.0, medieval-blacksmith-shop 6.0, medieval-gold-mine 7.0, small-wooden-bridge 1.2, stone-well 2.6, stone-head-statue 4.0, broken-column 2.5

**Ships, trains and things that fly:** large-pirate-ship 22.8, ghost-ship 20.7, viking-ship 10.8, shipwreck 16.9, steam-locomotive 4.0, rocket-ship 2.5, round-flying-saucer 4.2, spaceship 3.4, battle-robot 4.6

**Bosses and mobs to build after:** low-poly-orange-dragon 2.2, low-poly-fantasy-dragon 1.8, cyclops-monster 0.9, mushroom-king 1.6, cactus-monster 1.8, low-poly-tiki-monster 1.6, low-poly-orc-warrior 1.6, **skeleton-mage** 1.8, **skeleton-warrior** 1.8, **zombie** 1.8, **ghost** 1.6, low-poly-fantasy-slime 0.8, low-poly-ninja-slime 0.9, yeti 1.6, kraken-tentacle 5.0, pirate-shark-warrior 2.0, low-poly-shadow-imp 1.2, **mage** 1.9, **knight-in-armor** 1.9

**Animals:** low-poly-red-fox 0.5, low-poly-gray-wolf 0.8, low-poly-t-rex-dinosaur 5.2, low-poly-velociraptor-dinosaur 0.7, low-poly-triceratops-dinosaur 3.6, cute-penguin 0.9, cute-panda 0.9, shark 1.4, horse 1.8, **cube-elephant** 0.6, **cube-parrot** 0.6

**Weapons and tools:** wizards-staff 1.7, magic-wand 0.4, golden-sword 1.0, steel-sword 1.0, broadsword 1.1, battle-axe 1.1, double-headed-axe 1.1, fantasy-war-hammer 1.2, crossbow 0.3, wooden-bow 1.4, dagger 0.3, spear 2.0, pickaxe 0.9, stone-pickaxe 0.8, round-shield 0.7, golden-crown 0.1

**Treasure and dungeon:** green-crystal 0.3, purple-crystal 0.3, pink-crystal-cluster 0.2, rock-with-crystals 0.6, fantasy-treasure-chest 0.9, chest-full-of-gold 0.8, golden-chalice 0.2, potion-bottle 0.2, open-spell-book 0.3, stone-altar 1.0, burning-torch 0.5, cauldron 0.6, coffin 0.8, **spikes** 0.4, mine-entrance 4.5

**Furniture:** simple-wooden-table 0.8, school-chair 0.8, armchair 0.9, couch-with-pillows 0.8, bookshelf-with-books 2.2, fireplace 1.2, cozy-single-bed 0.7, kitchen-cabinet 0.9, floor-lamp 1.7, arcade-machine 1.8, vintage-grandfather-clock 2.2, round-fountain 1.0

**Trees and plants for a biome:** alien-tree 6.0, twisted-tree 5.0, dead-tree-with-a-skull 5.0, low-poly-savanna-acacia-tree 7.0, palm-tree-with-coconuts 7.0, crooked-pine-tree 5.0, bamboo 4.0, flowering-cactus 2.0, red-mushroom 0.1, birch-tree 8.0
