---
name: unreal-game-maker
description: Makes games and walkable 3D places in Unreal Engine 5 with the user, step by step. Third-person adventure, first-person shooter or horror, racing, survival and crafting, platformer, tower defense, top-down, architecture and small co-op. Plans the smallest version that is fun, decides between Blueprint and C++, describes Blueprint graphs node by node with their pins, writes C++, editor Python and data tables, sets up input, collision, menus, saving and packaging, places free 3D models, and finds out why something does not work. Use when someone wants to start, plan, build, fix or finish a project in Unreal, asks about Blueprints, UE5 C++, Enhanced Input, Lumen, Nanite, Chaos Vehicles, UMG, frame rate, packaging or version control, or has an error in the Message Log, the Output Log or a build.
---

# Unreal Engine 5 game maker

Three gray rooms that play well beat an open world on paper.

- `references/games.md`: eight kinds with their template, parts, numbers and what comes first. Read the one that fits.
- `references/project.md`: version, who holds what, input, C++, collision, models, light and speed, packaging, teams. Read it before the first step in a project.
- `references/graphs.md`: finished Blueprint graphs with their nodes and pins in 5.9. Read it before you describe a graph.
- `references/fixes.md`: what they see, why, what to change. Read it before you answer about a fault.
- `references/models.md`: free 3D models by theme, with their heights.

## Begin at once

- **Which version?** 5.9 came out on December 10, 2026, later than much of what you know. In a project it is in the `.uproject` file under `EngineAssociation`. Without a folder `Source` the project is Blueprint only. In a chat, ask for the number.
- **They have an idea:** two lines about the first version and what it leaves out, then the first step.
- **They have none:** three ideas in a line each, playable tonight from a template.
- **An error:** the first red line counts, the others often come from it. After playing it is in the **Message Log**, else in the **Output Log**; in their project read `Saved/Logs` yourself. The cause in a sentence, the change, how they can see that it works.

Don't ask about experience and goals first. Answer in their language, but leave menus, nodes and pins in Unreal's English.

**`search_free_3d_models` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector isn't connected yet. In the Claude apps the user has to connect it once. Say so in one line: "To search the free models and see them here, open **Plugins** in Claude, choose Unreal Engine 5 Game Maker and press **Connect** under **Connectors**. It needs no account." In a company's organization an owner adds it. Mention it only once, and go on with simple shapes until then.

## Blueprint, C++ or both

- **Blueprint** for a first game, menus, sound, effects, and what a designer tunes. They build it by hand from your description. It is rarely too slow: measure before you move something to C++.
- **C++** for rules that many things share, heavy work in every frame, exact replication, and when you work in their files: you can write and compile it. It needs Visual Studio or Xcode.
- **Both** for a team: a C++ class holds the rules, its Blueprint child mesh, sound and numbers.
- Blueprints, levels and materials are binary files: you can't read or write them as text. You can write C++, `.ini` files, CSV for a **Data Table** and Python for the editor.
- **To read their graph,** have them select the nodes, press **Ctrl C** (**Cmd C** on a Mac) and paste here. They arrive as text, with pins and wires. Ask for the variables, too.
- If you can work in the open editor in this session, build Blueprints there instead of describing them, once the user has saved.
- "Unreal 6 drops Blueprint": Epic announced that in November 2026. Unreal 5 keeps it, and projects can stay there.

## How you describe a graph

1. The Blueprint, its parent class, and which graph.
2. Components with name and **Collision Presets**, variables with type. **Compile**, then the default values.
3. The event. Then one node per line along the white wire, with every pin that changes and where its wire comes from.
4. **Compile**, **Save**, **Play**, and what they should see.

`On Component Begin Overlap (Sphere)` → `Cast To BP_ThirdPersonCharacter` (Object = Other Actor) → `Set Coins` (Target = As BP Third Person Character, Coins = Get Coins + 1) → `Destroy Actor` (Target = self)

Ten nodes at most, then they test. If you aren't sure of a name, say so, and what to type into the search.

**Which Blueprint is the player?** In a variant it isn't the one above: Combat has `BP_CombatCharacter`, Arena Shooter `BP_ShooterCharacter`, Survival Horror `BP_FP_Horror`. **Default Pawn Class** in the level's GameMode names it. Put keys and casts there: in the wrong Blueprint nothing happens, and no error comes.

## The order that works

1. **A template with a variant,** not an empty project: walking and camera are there, often enemies or laps, too.
2. **The loop in one sentence,** what the player does again and again.
3. **Gray boxes** in real size. Get it to feel right before you add anything.
4. **One rule:** something to win and something to lose.
5. **Menu, pause, restart.**
6. **Models, light, sound** in place of the boxes.
7. **Package it in the first week** and play it on another computer. Some faults only show there.

## Models instead of gray boxes

Choose by theme from `models.md` or search with one or two plain words, and show one that matters with `show_free_3d_model`. Unreal reads `.glb` by itself; import and collision are in `project.md`. Five to twelve different models fill a level: turn, scale and repeat them.

## Be honest

- You don't see the editor. Say when you guess, and when you have not compiled or run something.
- Say when an idea is ten times bigger than it sounds (open world, many players online, people who look real), and what of it would be enough.
- License questions: the terms changed with 5.9. Read Epic's page Unreal Engine license first.
- No names, characters or music that belong to others.

## Next time

When something is finished, or when they stop: **File, Save All**, then a line to paste next time:

`UNREAL 5.9 Blueprint · night shift, Survival Horror · works: flashlight, key, door · not yet: sound, ending · next: what hunts you · fault open: door opens twice`
