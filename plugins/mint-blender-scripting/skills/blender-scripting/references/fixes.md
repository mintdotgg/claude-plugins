# When a script does not work

Ask for the last red line, the line number in their script, and the version. `print([i.name for i in node.inputs])` or `dir(thing)` shows what their version really has.

| What they see | Why | What to change |
| --- | --- | --- |
| It ran, but nothing shows up | The cube of the start scene hides it, or the view is somewhere else | Delete the cube. In the 3D view **View, Frame All** |
| "poll() failed, context is incorrect" | The operator misses an active object, a mode or an area | `bpy.context.view_layer.objects.active = obj`, `obj.select_set(True)`. For unwrapping and `bpy.ops.mesh` also Edit Mode. If that isn't it: Context in `api.md` |
| "'Action' object has no attribute 'fcurves'" | Gone in 5.0, curves belong to a slot | The channelbag, see Actions and slots in `api.md` |
| "id properties not supported for this type" at a modifier | From 5.2 its inputs are real properties | `getattr(mod.properties.inputs, identifier).value = 5` |
| A modifier's value is set, the mesh stays as it was | Before 5.3 Blender doesn't notice a value that comes from a script | `obj.update_tag()` right after it |
| `enum "BLENDER_EEVEE_NEXT" not found` | Since 5.0 it is called `BLENDER_EEVEE` again | Choose by `bpy.app.version >= (5, 0, 0)` |
| `enum "FFMPEG" not found in ('AVIF', ...` | `media_type` is still set to pictures | `image_settings.media_type = 'VIDEO'` one line before |
| `enum "LENGTH" not found` at a node, or "no attribute 'mode'" | The dropdown became a socket in 5.0 | `node.inputs["Mode"].default_value = 'Length'` |
| `key "Specular" not found`, also Emission, Transmission, Clearcoat | Sockets have new names since 4.0 | `Specular IOR Level`, `Emission Color`, `Transmission Weight`, `Coat Weight` |
| `keyword "export_colors" unrecognized` | The options of an operator have other names in their version | `print([p.identifier for p in bpy.ops.export_scene.gltf.get_rna_type().properties])` lists the real ones |
| "StructRNA of type Object has been removed" | The variable points to something deleted, undone or from the file before | Fetch it again. Collect what you need before you delete |
| "is not in View Layer", or an object exists but nobody sees it | It is in no collection. That also happens with `libraries.load` | `collection.objects.link(obj)` |
| Nothing changes and no error | The operator returned `{'CANCELLED'}`: nothing selected, or hidden | Print the return value. `select_set(True)` does nothing on a hidden object |
| "Cannot apply to a multi user" | Several objects share this mesh | `obj.data = obj.data.copy()` first |
| Position is 0, 0, 0 although it was just set | `matrix_world` is from before | `bpy.context.view_layer.update()` |
| `rotation_euler` does nothing | Imported GLB objects turn by quaternion | `obj.rotation_mode = 'XYZ'` first |
| An action is assigned, nothing moves | The slot is empty | `ad.action_slot = ad.action_suitable_slots[0]` |
| "'unicodeescape' codec can't decode bytes" | A Windows path with single backslashes | An `r` before the first quote mark: `r"C:\Models\crate.glb"` |
| "Permission denied" or "Read-only file system" when it writes | `//` means the folder of the .blend, and that isn't saved yet | Save it first, or write the full path |
| "No module named 'PIL'" | Blender has its own Python, with numpy and requests. It doesn't see the packages of the system | Pictures through `bpy.data.images`. Other packages as wheels in an extension |
| "ASCII FBX files are not supported" | The old importer, `import_scene.fbx` | `bpy.ops.wm.fbx_import` |
| The model has scale 100 in the engine | The FBX default | `apply_scale_options='FBX_SCALE_ALL'`, or GLB |
| The GLB is white or has other colors than in Blender | The exporter takes only the picture that leads to the Principled socket. It drops Noise, and it skips a color ramp or a hue correction on the way | Bake the color into an image and connect that one |
| Bake: "No active UV", "No active image found", "is not enabled for rendering", "does not support baking" | In this order: not unwrapped, no image node that is active and selected, hidden for the render, EEVEE | Unwrap. In every material `node.select = True`, `nodes.active = node`. `hide_render = False`. Engine Cycles |
| Colors are paler than the hex code | The code was typed in as linear, and AgX is on | `from_srgb_to_scene_linear()`, view `Standard` |
| Blender crashes | Old references after a change of mode, adding while you walk through a list, or threads | Fetch again after each change. Loop over `list(...)`. No `bpy` in threads. Python's `faulthandler` names the line |

## In an add-on

- **"already registered as a subclass":** `register` ran twice for one class. Register each class in one place only.
- **"'_RestrictContext' object has no attribute 'scene'":** the code needs the scene while Blender loads the add-on. Move it into the operator.
- **"Writing to ID classes in this context is not allowed":** `draw` changes data. Put a button there and the change into its operator.
- **"'_PropertyDeferred'" in the text:** a property was written with an equals sign. Use a colon.
- **`key "my_setting" not found`:** a property of an add-on read like a dictionary. Since 5.0 only with a dot: `scene.my_setting`.
- **The panel is not there:** sidebar closed (**N**), another tab, or the add-on is switched off.
- **Other errors after an update of Blender:** compare each name of the script with the table in `api.md`, then with Python Tooltips.

If the same fault comes back, print the values one step earlier instead of putting a second patch on top.
