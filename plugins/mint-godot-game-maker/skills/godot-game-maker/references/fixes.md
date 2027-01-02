# When something does not work

Ask for the red line in **Output** or **Debugger**. It names the script and the line.

| What they see | Why | What to change |
| --- | --- | --- |
| "Invalid access to property ... on a base object of type 'Nil'" | The node was not found | The path or the name is wrong, or the variable is filled before the scene is ready. `@onready` |
| "Identifier not declared" for something from a video | Names of Godot 3 | The new name: `CharacterBody3D`, `@export`, `await`, `instantiate()` |
| The player falls through the floor | The floor has no shape, or the layers don't meet | **Debug, Visible Collision Shapes**, then layer and mask |
| The player shakes on slopes or stairs | It is moved twice, or the shape is scaled | Only `move_and_slide()` once in `_physics_process`; scale of the body 1 |
| The jump sometimes does not come | The key was pressed just before landing or just after leaving the edge, when `is_on_floor()` is false | Keep the press for 0.1 s, and allow the jump until 0.1 s after the edge |
| The area does not notice anything | `monitoring` off, mask wrong, or the signal is not connected | Open the **Signals** dock (before 4.6: the **Node** tab beside the Inspector). A connected signal has the name of its function listed below it |
| It fires twice | Two shapes, or connected twice: in the editor and in the code | Once only |
| Everything moves faster on another computer | Movement without `delta`, or in `_process` | Into `_physics_process`. Multiply by `delta` when you add gravity or acceleration to `velocity`, or move something by setting its position. Don't multiply the finished `velocity` by `delta`, `move_and_slide()` already does that |
| The mouse leaves the window | It is not captured | `Input.MOUSE_MODE_CAPTURED` at the start, free again with Escape |
| The model looks away from where it goes | It looks along +Z | Turn it by 180 degrees inside its parent |
| The model is black or dull | No sky to reflect | WorldEnvironment with a sky |
| It is white | Its textures were not imported | Look at the file in the import window, then **Reimport** |
| The enemy stands still | No navigation mesh, or the target is set before the first physics frame | Bake the NavigationRegion3D. Wait for one physics frame before the first target |
| The enemy runs against walls | The mesh ignores the walls, or the radius is too small | Walls have to be children of the NavigationRegion3D in the scene tree. Set **Agent Radius** in its NavigationMesh, not in NavigationAgent3D, a little larger than the enemy, and bake again |
| Shadows flicker | The bias is too small or the distance too large | **Shadow, Normal Bias** a little up first, then **Bias**. **Directional Shadow, Max Distance** to about 60 |
| It runs in the editor, not after the export | Capital letters in names, or files that were not taken along | The last paragraph of `scenes.md` |
| It gets slower and slower | Shots and effects are never removed | `queue_free()`. **Debugger, Monitors** shows the number of nodes |

If the same fault comes back, look for its cause one step earlier instead of putting a second patch on top.
