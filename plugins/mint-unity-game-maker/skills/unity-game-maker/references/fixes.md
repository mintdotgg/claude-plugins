# When something does not work

The first red line in the **Console** counts. Double-click leads to the line.

| What they see | Why | What to change |
| --- | --- | --- |
| UnassignedReferenceException or NullReferenceException | The first: a field in the Inspector is empty, and the message names it. The second: mostly `GetComponent` or `Find` found nothing | Look at the object while it runs: "None" stands where something is missing |
| The script can't be added to an object | Some script has an error, or the file holds several classes and none has the name of the file | Same name. Repair all red lines first, before that nothing compiles |
| "InvalidOperationException ... Input" | Old input in a project that is set to the new one | Use actions of the Input System. **Active Input Handling** on **Both** helps only for a while on a computer: Android doesn't support it, and the Editor has to restart |
| Changes are gone after stopping | Made while **Play** was on | Stop first. In **Preferences, Colors** give Play mode another tint |
| The trigger does nothing | No Rigidbody on either side, **Is Trigger** off, or the layers don't meet | Switch on **Is Trigger** on the coin or door, give one of the two a Rigidbody or a CharacterController, and check their layers in the matrix |
| It fires twice | Two colliders on the figure | Check the root object instead of the collider, or remember in a bool that the coin was already taken |
| The figure shakes | It is moved in `Update` and in physics, or the camera follows in `Update` | Movement in one place. Camera in `LateUpdate`, Interpolate on |
| The jump sometimes does not come | The key press is read in `FixedUpdate` | Note it in `Update`, use it in `FixedUpdate`. Still allow the jump for 0.1 s after the player leaves an edge |
| It falls through the floor | The collider is a trigger, or it is too fast | **Collision Detection: Continuous** for fast things |
| Faster on another computer | Movement without `Time.deltaTime` | Times `Time.deltaTime`; not for mouse movement and not for `linearVelocity` |
| Everything is magenta | The material belongs to another pipeline | Back up the project first, this can't be undone. Then **Window, Rendering, Render Pipeline Converter**, or set the shader to URP/Lit by hand. It doesn't convert custom shaders |
| The `.glb` shows only an icon | glTFast is missing | The first step under Free models in `project.md` |
| Model very dark | No sky or no light from the environment | **Window, Rendering, Lighting, Environment**, then **Generate Lighting** |
| The enemy does not move: "not on a NavMesh" | Nothing baked, or it starts above the mesh | Package AI Navigation, a **NavMeshSurface** on the floor, **Bake** |
| The figure slides in one pose | The number never arrives in the Animator, or no controller is set | Watch the Animator window while it runs. Clips from a `.glb` already loop. To stop a jump from repeating, duplicate the clip and switch **Loop Time** off in the copy |
| It works in the editor, not in the build | The scene is not in the list, or a file is read from `Assets` | Build Profiles. Put such files in `Resources` and read them with `Resources.Load`. Files in `StreamingAssets` need `UnityWebRequest` on Android and the web |
| Slow | Too much light with shadows, too many single objects | **Window, Analysis, Profiler** first. Then change one thing, and look again |

If the same fault comes back, look for its cause one step earlier instead of putting a second patch on top.
