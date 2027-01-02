# When something does not work

The first error counts, the others often come from it. **Java:** `logs/latest.log` in the game folder, after a crash the newest file in `crash-reports`. In the user's folder the game folder is `AppData/Roaming/.minecraft` on Windows and `Library/Application Support/minecraft` on a Mac. **Java server:** `logs/latest.log` beside the server. **Bedrock:** the content log, switched on in the settings under **Creator**.

Rows without "Bedrock" are about Java.

| What they see | Why | What to change |
| --- | --- | --- |
| `/datapack list` doesn't show the pack | `pack.mcmeta` lies one folder too deep, is really called `pack.mcmeta.txt`, or has a typing error | It lies at the top of the folder or zip, beside `data`. Show file endings in the file manager |
| The pack is there, nothing of it works | Folder names of another version (`functions`, `recipes`), or capital letters | The list in `java.md`. Small letters everywhere |
| "Reload failed; keeping old data", or the world offers **Safe Mode** | One file can't be read. Since 26.3 a single recipe, loot table, predicate or advancement stops everything; before, only that one was missing | The log says "Errors in element ruby:..." and under it what is wrong. Often a comma, no `cookingtime`, `result` without `id` (since 1.20.5), or an ingredient as an object instead of `"minecraft:stick"` or `"#minecraft:planks"` (since 1.21.2). Repair the file first, then open the world |
| "Unknown function" though the file exists, or nothing runs every tick any more | One line can't be read, often because it begins with a slash. Then the whole function is left out, and if `tick.json` lists it, the tick functions of all packs stop | The log names the line. Type it into the chat: it shows the spot |
| A command from a guide turns red, a name shows quotes and brackets, or a mob comes without its armor | It was written for another version, or it is longer than the 256 characters of the chat | Type it again up to the red spot and press Tab: the game offers what fits. A long one goes into a function. Since 1.21.5 a name is `custom_name={text:"Storm",color:"aqua"}` and armor `equipment:{head:{id:"iron_helmet"}}`; `ArmorItems` is skipped without a message |
| A change does nothing | `/reload` was forgotten, or it doesn't read this kind of file | Dimension, biome, enchantment, damage type: leave the world and open it again. The warning about experimental features is normal then |
| A rare drop comes every time, or always just one piece | The loot table still says `conditions` and `functions`, which are skipped since 26.3 | `condition`, `modifier`, `type`: "Renamed in 2026" in `java.md` |
| Purple and black cube in the hand, or the name `item.ruby.ruby` | The chain from the item to the picture is broken, or the language file has no entry | `items`, `models/item`, `textures/item`, the same name in each, and `"item.ruby.ruby":"Ruby"` in `lang/en_us.json`. Is the resource pack on? Then F3 and T. On a server `resource-pack` in `server.properties` sends it to everybody |
| A sign no longer runs its command | Since 26.3 new signs may not do that | `allow_op_features:true` in the data of the sign |
| The game starts without the mod, or names mods that don't fit | Another loader or game version, or Fabric API is missing | The file name says both. Fabric API lies beside it in `mods` |
| Crash at the start, "Item id not set" or "Block id not set" | `setId` is missing, for a block or for its item too | `setId` before the item or block is created |
| "class file version 69" | Built with Java 25, started with an older one | Java 25 for 26.1 and newer, in the launcher, the IDE and the server |
| The block drops nothing | No loot table, or it wants a tool and no tag names one | `loot_table/blocks/<name>.json`, `mineable/pickaxe`, `needs_iron_tool` |
| Runs alone, crashes on the server with `net/minecraft/client`, or things happen twice | Client code in the common part, or code that runs on both sides | Move it to the client class. Change the world only if `!level.isClientSide()` |
| The plugin is missing in `/plugins` | A typing error in `main`, or `api-version` is newer than the server | Package and class exactly, the version of the server |
| Bedrock: the pack doesn't appear | The manifest is broken, or it uses one UUID twice | Check commas and brackets, a new UUID in every place |
| Bedrock: `/give` or `/summon` doesn't know the name | The behavior pack isn't active in this world, or its file has an error | Leave the world and **Activate** both packs in its settings. The content log names the file |
| Bedrock: the old state after a change | `/reload` reads only scripts and functions, a second copy lies in `behavior_packs`, or the same `.mcaddon` came again | `/reload all`, or leave the world and enter it again. Delete the other copy. Raise `version` for every new `.mcaddon` |
| Bedrock: the block has no texture | The short name isn't in `terrain_texture.json`, or geometry or material is missing | Both components, and the same short name in both files |
| Bedrock: "early execution" or "required privileges" | The script asks for the world too soon, or changes it in a before event | `world.afterEvents.worldLoad`, or `system.run` |

After the repair say how they can see that it is right again.
