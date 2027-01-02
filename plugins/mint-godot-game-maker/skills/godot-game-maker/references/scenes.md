# Scenes, light, saving, export

## What a scene is made of

- **Moves by the rules of the game** (player, enemy): CharacterBody3D. Set `velocity`, call `move_and_slide()`, ask `is_on_floor()`.
- **Falls and rolls by itself** (barrel, ball): RigidBody3D. Push it with an impulse, never set its place.
- **Stands** (floor, house): StaticBody3D. **Moves and carries** (lift, platform): AnimatableBody3D.
- **Only notices** (coin, checkpoint, door): Area3D with the signal `body_entered`.
- Each needs a CollisionShape3D as a child. Change the size in the shape's own settings (radius, height, size), never with the node's **Scale**.

The model is a child of the body, not the other way around. So it can be changed without touching the game.

## Who talks to whom

Down: a node calls its children. Up: it emits a signal, and who owns it listens. Across: a group (`get_tree().call_group`) or one autoload for what really belongs to the whole game: points, settings, saving. One autoload, not seven.

**Collision layers** with names, in the project settings: 1 world, 2 player, 3 enemies, 4 things to collect. Layer is what I am, mask is what I look for. Most things that "don't react" are wrong here.

## Keys

In **Project, Project Settings, Input Map**, named after what they do (`move_left`, `jump`, `use`) and a gamepad beside the keyboard. `Input.get_vector` gives the direction and already has the dead zone.

## Free models

1. The `.glb` files into `res://models/`. Godot imports them when its window comes to the front.
2. In the level: drag the file in. It stands on the ground at height 0, size 1.
3. **Collision:** double-click the file in the FileSystem. In the **Scene** tab choose the node that holds the mesh, not the entry in the **Meshes** tab. Switch on **Physics**, body type **Static** (**StaticBody3D** since 4.6), and as shape **Simple Convex** (**Single Convex** since 4.6) for solid things, **Trimesh** for what one walks into, such as houses and arches. Then press **Reimport**. For trees a cylinder in the middle, made by hand, is better.
4. Characters with animations bring an AnimationPlayer along. For those that repeat, choose the animation in the same window and set **Loop Mode** to **Linear**.
5. Godot's forward is -Z, the models look along +Z. Turn the model by 180 degrees inside its moving parent.
6. Hundreds of the same one: MultiMeshInstance3D.

## Light that looks like something

A DirectionalLight3D with shadows, a WorldEnvironment with a sky and **Tonemap** on Filmic or AgX, a little fog. Indoors few lights with shadows, more without. First the exposure, then the colors. In the **Compatibility** renderer (web, old phones) several effects are missing: choose the renderer on the first day.

## Changing levels and saving

`change_scene_to_file` throws everything away that isn't in an autoload. Save to `user://`, as a dictionary in JSON or as a Resource of one's own, with a number for the version of the file. Save at checkpoints, not every second. Never load a saved Resource that came from somebody else: it can carry a script.

## Export

**Editor, Manage Export Templates** once, then **Project, Export**. Capital letters in file names count after the export, also when they didn't in the editor. Files that are only read by code (JSON, text) have to be named in the filter under **Resources**. For the web take the renderer Compatibility, and try it in the browser of a phone.
