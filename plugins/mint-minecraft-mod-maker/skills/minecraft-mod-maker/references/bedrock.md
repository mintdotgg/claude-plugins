# Bedrock Edition, 26.71 on January 2, 2027

In files the number keeps its old form: 26.70 is `1.26.70` or `[1,26,70]`.

## Two packs

The behavior pack says what things do, the resource pack how they look and what they are called. Each is a folder with a `manifest.json`:

`{"format_version":2,"header":{"name":"Ruby","description":"Ruby","uuid":"A","version":[1,0,0],"min_engine_version":[1,26,70]},"modules":[{"type":"data","uuid":"B","version":[1,0,0]}],"dependencies":[{"uuid":"the header uuid of the resource pack","version":[1,0,0]}]}`

In the resource pack the type is `resources`. `min_engine_version` is the oldest game that may load the pack. A, B and C stand for random UUIDs: a new one for every place, 4 in two packs, never one from an example. With a script come a module `{"type":"script","language":"javascript","entry":"scripts/main.js","uuid":"C","version":[1,0,0]}` and a dependency `{"module_name":"@minecraft/server","version":"2.12.0"}`.

**Where on Windows:** in the user's folder `AppData/Roaming/Minecraft Bedrock/users/shared/games/com.mojang`, `development_behavior_packs` and `development_resource_packs`. Old guides name `LocalState`; the game left it with 1.21.120.

## Versions that belong together

| Game | 26.0 | 26.10 | 26.20 | 26.30 | 26.40 | 26.50 | 26.60 | 26.70 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `@minecraft/server` | 2.5.0 | 2.6.0 | 2.7.0 | 2.8.0 | 2.9.0 | 2.10.0 | 2.11.0 | 2.12.0 |

`@minecraft/server-ui` is 2.4.0 in 26.70. A newer game runs lower stable numbers, so take a lower one if friends have an older game. A `-beta` number needs the experiment **Beta APIs** and often breaks with the next update.

Every JSON file has its own `format_version`, and its field names belong to it. Take both from the same version. What changed:

- Block tags (1.26.20): `"minecraft:tags":["ruby:gem"]`, no longer `tag:...` keys. Items write `"minecraft:tags":{"tags":[...]}`.
- `minecraft:destructible_by_mining` (1.26.70): `base_time_to_destroy` instead of `seconds_to_destroy`. It is the hardness: calcite 0.75, the game's ores 3. Pickaxes mine it fast only with the block tag `minecraft:is_pickaxe_item_destructible`.
- `minecraft:collision_box`: a list since 1.26.60, even for one box, and since 1.26.70 with `min` and `max`: `[{"min":[0,0,0],"max":[16,8,16]}]`. Before, `origin` and `size`.

## Block, item, mob

- **Block:** `blocks/ruby_ore.json` with `minecraft:block`, an `identifier`, and as components always both `minecraft:geometry` (`minecraft:geometry.full_block`) and `minecraft:material_instances`. Then mining time, `minecraft:loot`, `minecraft:light_emission` 0 to 15. In the resource pack: the short texture name in `textures/terrain_texture.json`, the name in `texts/en_US.lang` as `tile.ruby:ruby_ore.name=Ruby Ore`. A shape of your own from Blockbench may measure 30 x 30 x 30 pixels; 16 are one block.
- **Item:** `items/ruby.json` with `"minecraft:icon":"ruby"`, which stands in `textures/item_texture.json`; `minecraft:display_name`, `minecraft:max_stack_size`; for tools `minecraft:hand_equipped`, `minecraft:durability`, `minecraft:damage`, `minecraft:digger`.
- Both need `"menu_category":{"category":"items"}` (or `construction`, `nature`, `equipment`) in `description`, or only `/give` finds them.
- **Mob:** `entities/` in the behavior pack, `entity/`, `models/entity/` and `textures/entity/` in the resource pack, `spawn_rules/` to meet it in the world. Begin with a copy of the most similar mob from Mojang's Bedrock samples and give it its own `identifier`; at first it can keep the game's texture and geometry.
- **Ore in the ground:** `features/ruby_ore_feature.json` (`minecraft:ore_feature`) and a file in `feature_rules/` with `"placement_pass":"underground_pass"`, a `minecraft:biome_filter` on the tag `overworld` and a `distribution`: `iterations` 10, `x` and `z` uniform from 0 to 16, `y` by height. Each file has the name of its identifier without the namespace.
- **Dimension:** a file in `dimensions/` since 26.50. It is empty space, you build what is in it.
- Loot tables here keep the old words `conditions`, `functions`, `function`.

## Script

- When `scripts/main.js` starts, the world isn't there yet. At the top only subscribe to events. The rest goes into `world.afterEvents.worldLoad`; `worldInitialize` is gone.
- An item or a block that does something: `system.beforeEvents.startup.subscribe(e => e.itemComponentRegistry.registerCustomComponent("ruby:storm", { onUse(ev) { ... } }))`, and in the item `"ruby:storm":{}` beside the other components, from `format_version` 1.21.90 on. Items know `onUse`, `onUseOn`, `onHitEntity`; blocks `onPlayerInteract`, `onStepOn`, `onPlace`, and `onTick` together with `minecraft:tick`.
- In a `beforeEvents` function and in a command of your own nothing may change the world. Put that into `system.run(() => { ... })`.
- Chat events are only in beta. Use a command of your own (`customCommandRegistry`).
- What must survive a restart: `world.setDynamicProperty`. Menus: `ActionFormData` and `ModalFormData` from `@minecraft/server-ui`.

## Try it

1. **Create New World** with cheats on (they switch the achievements of that world off), then in its settings **Behavior Packs**, **MY PACKS**, **Activate**, and the same under **Resource Packs**. In the game's own settings, **Creator**, switch on the content log.
2. After a change: `/reload` for scripts and functions, `/reload all` for everything else. If that doesn't show it, leave the world and enter it again; for pictures and the manifest restart the game. Friends who join are asked to load the packs.
3. **Phone or tablet:** put both packs as `.mcpack` into one zip named `.mcaddon`, send it over, tap it and open it with Minecraft. Send the next one with a higher `version` in both manifests, the same one is ignored.
4. **Console:** it can't open such files. Upload the world with its packs from a computer to a Realm (a paid subscription) and join it from the console.
