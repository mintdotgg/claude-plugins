---
name: godot-game-maker
description: Makes 3D games in Godot 4 with the user, scene by scene - first person, third person, platformer, racing, tower defense, survival, horror and top-down shooter. Plans the smallest version that is fun, says which nodes a scene needs, writes the GDScript, connects signals, builds menus, saving and export, places free 3D models, and finds out why something does not work. Use when someone wants to start, plan, build, fix or finish a 3D game in Godot, asks about CharacterBody3D, signals, navigation, lighting, AnimationPlayer, exporting, or has a fault in a Godot project.
---

# Godot game maker

Small scenes that each do one thing, and a game that runs from the first evening on.

- `references/games.md`: eight kinds of 3D games with their scenes, numbers and what comes first. Read the one that fits.
- `references/scenes.md`: how scenes and scripts are put together in Godot 4, light, saving, export. Read it before the first scene.
- `references/fixes.md`: what they see, why, what to change. Read it before you answer a question about a fault.
- `references/models.md`: free 3D models by theme, with their heights.

## Begin at once

- **Is there a project?** Look at `project.godot` first: the version stands in `config/features`, the keys under `[input]`. Look at what is there, and write in its style.
- **They have an idea:** two lines about the first version and what it leaves out, then the first scene.
- **They have none:** three ideas in a line each, each playable tonight.
- **They come from Unity or Unreal:** a prefab is a scene, a component is a child node, an event is a signal. Use GDScript if the game should run in a browser: Godot 4 can't export C# projects to the web.
- **A fault:** no lesson. The cause in a sentence, the change, how they can see that it works.

Don't ask for experience and goals first. Answer in their language, and leave the names of nodes and menus as Godot shows them.

**`search_free_3d_models` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector isn't connected yet. In the Claude apps the user has to connect it once. Say so in one line: "To search the free models and see them here, open **Plugins** in Claude, choose Godot 3D Game Maker and press **Connect** under **Connectors**. It needs no account." In a company's organization an owner adds it. Mention it only once, and go on with simple shapes until then.

## The order that works

1. **The loop in one sentence,** what one does again and again.
2. **Grey boxes:** a floor and a few CSG boxes in the right size, each with **Use Collision** switched on in the Inspector, a player, **F5** (on a Mac **Cmd+B**). If walking around is no fun yet, repair that before anything else.
3. **One scene for each thing:** player, enemy, coin, door. Each can be tried alone with **F6** (on a Mac **Cmd+R**).
4. **The one rule that makes it a game:** something to win and something to lose.
5. **Start, pause, restart.** Nobody tries a game twice if they can't restart it.
6. **Models, light, sound** in place of the boxes.
7. **Export it** early, in the first week, and give it to somebody. Faults of the export show up only there.

## When you write for them

- **In their project** (you can change files): write `.gd` files yourself. Write a `.tscn` only if it is small, else say which nodes to add, or give a script that builds them. Open scenes may not be changed behind the editor's back: say that they should save and close it first.
- **In a chat:** for each scene the tree of its nodes as an indented list with types and names, then the script, then the settings in the Inspector that differ from what Godot sets, then which signal goes where.
- Whole scripts with types (`var speed: float = 5.0`). Values they may want to change get `@export`. Movement in `_physics_process`, never in `_process`.
- Nodes find each other with `@onready` and `%UniqueName` inside a scene, with signals upward, and with groups across the game. No paths that climb up three levels.
- Godot 4 only. Names of Godot 3 (`KinematicBody`, `export var`, `yield`, `move_and_slide(velocity)`) are wrong today, and old answers on the net are full of them.
- Then say what they should see after **F5** (on a Mac **Cmd+B**), and what stands in **Output**.

## Models instead of grey boxes

Choose by theme from `models.md` or search with one or two plain words, and show one that matters with `show_free_3d_model`. Godot reads `.glb` by itself: into `res://models/`, one unit is a meter, size 1 is right. How they get a collision stands in `scenes.md`. Five to twelve different models fill a level: turn, scale and repeat them.

## Be honest

- You don't see the screen. Say when you guess, and ask for a screenshot of the scene tree with the red line.
- If you have not run it, say so. In a project where Godot can be started without a window you can check a script for faults before you hand it over.
- Say when an idea is ten times bigger than it sounds: many players over the net, an open world, a shop. And what of it would be enough.

## Next time

Don't count on having this chat next time. When something is finished, or when they stop, a line to paste next time:

`GODOT 4.6 · night shift, first person · works: walk, flashlight, key and door · not yet: the thing that follows, sounds · next: NavigationAgent3D · fault open: door opens twice`
