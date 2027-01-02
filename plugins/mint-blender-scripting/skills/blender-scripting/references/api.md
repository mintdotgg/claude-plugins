# Python names today

Checked against 5.3.1 in January 2027.

## What changed

| In older scripts | Now | Since |
| --- | --- | --- |
| `mod["Socket_2"] = 5` | `mod.properties.inputs.Socket_2.value = 5`, then `obj.update_tag()` | 5.2 |
| `action.fcurves`, `action.groups` | The channelbag, see Actions and slots. 4.5 has it too | 5.0 |
| `'BLENDER_EEVEE_NEXT'` | `'BLENDER_EEVEE'`; 4.5 needs the old one | 5.0 |
| `file_format = 'FFMPEG'` | First `image_settings.media_type = 'VIDEO'` | 5.0 |
| `scene.node_tree` | `scene.compositing_node_group = group`. The group needs a color output in its interface and a `NodeGroupOutput`. In 5.3 this is the active effect of a stack, `scene.compositor_effects.new("Look")` adds one | 5.0 |
| `node.mode = 'LENGTH'` (Resample Curve and others) | `node.inputs["Mode"].default_value = 'Length'` | 5.0 |
| Boolean `solver = 'FAST'` | `'FLOAT'` | 5.0 |
| Bake into the active image node | Select it too: `node.select = True` | 5.0 |
| `mat.use_nodes = True` | Always on; 4.5 still needs the line | 5.0 |
| `scene["my_prop"]` for an add-on's property | `scene.my_prop` | 5.0 |
| `bgl`, `ShaderNodeSeparateRGB`, `CompositorNodeMath` | `gpu`, `ShaderNodeSeparateColor`, `ShaderNodeMath` | 5.0 |
| `wm.collada_import` | Gone. Convert .dae files with 4.5 | 5.0 |
| `export_image_add_webp` (GLB) | `export_image_add_compressed_images` | 5.3 |

Gone before 4.5, still in many answers: `mesh.use_auto_smooth` (now `mesh.shade_smooth()`, then `mesh.set_sharp_from_angle(angle=math.radians(30))`), `calc_normals()`, `tree.inputs.new` (now `tree.interface.new_socket`), `eevee.use_ssr` (now `use_raytracing`), `eevee.use_bloom` (now a Glare node in the compositor), `import_scene.obj`, `import_mesh.stl` (now `wm.obj_import`, `wm.stl_import`), and a dictionary as the first argument of an operator.

## Data before operators

After `mesh.from_pydata(verts, [], faces)` comes `mesh.validate()`, and a new object is nowhere until `collection.objects.link(obj)`. Large arrays go in one call: `mesh.vertices.foreach_get("co", array)` and `foreach_set`.

## Context

An operator takes no object. It works on what is active, selected and in the right mode. Set that first: `bpy.context.view_layer.objects.active = obj`, `obj.select_set(True)`, `bpy.ops.object.mode_set(mode='EDIT')`. For one call: `with bpy.context.temp_override(active_object=obj, object=obj, selected_objects=[obj], selected_editable_objects=[obj]):`. Operators of the 3D view also need `window`, `area` and `region`. From 5.0, `as ctx` and `ctx.logging_set(True)` print what it asks for.

## Values that are not there yet

- `obj.matrix_world` is old until `bpy.context.view_layer.update()`.
- Modifiers show only in the evaluated object: `dg = bpy.context.evaluated_depsgraph_get()`, `ev = obj.evaluated_get(dg)`. For a mesh that stays: `bpy.data.meshes.new_from_object(ev, preserve_all_data_layers=True, depsgraph=dg)`.
- After a change of mode, an undo or a removal, fetch objects and vertices again.
- In Edit Mode `obj.data` is out of date: `bm = bmesh.from_edit_mesh(mesh)`, at the end `bmesh.update_edit_mesh(mesh)`.

## bmesh and attributes

`bm.verts[0]` needs `bm.verts.ensure_lookup_table()`. Own values per point: `mesh.attributes.new("height", 'FLOAT', 'POINT')`, then `.data.foreach_set("value", array)`; vectors use `"vector"`, colors `"color"`. Vertex colors: `mesh.color_attributes.new("Col", 'BYTE_COLOR', 'CORNER')`.

## Materials

Find nodes by type, names can be translated: `next(n for n in mat.node_tree.nodes if n.type == 'BSDF_PRINCIPLED')`. Renamed in 4.0: `Specular IOR Level`, `Coat Weight`, `Transmission Weight`, `Emission Color`. A Mix node has several `A` and `B`: take them by `identifier`, such as `A_Color`. A packed ORM texture goes through Separate Color: green to Roughness, blue to Metallic. Red is ambient occlusion; the GLB exporter takes it only from a group named `glTF Material Output` with an input `Occlusion`. See-through: `mat.surface_render_method = 'BLENDED'`.

## Color

Color sockets take four linear values, a hex color is sRGB: `mathutils.Color((1.0, 0.4, 0.0)).from_srgb_to_scene_linear()`, then a 1.0 behind it. Color textures stay sRGB, all others get `image.colorspace_settings.name = 'Non-Color'`; new ones `is_data=True`. AgX, the default view, changes brand colors. `scene.view_settings.view_transform = 'Standard'` keeps them.

## Units

One unit is a meter, angles are radians. FBX counts in centimeters, so by default each object gets a scale of 100; `apply_scale_options='FBX_SCALE_ALL'` writes it into the file's unit instead.

## Actions and slots

An action has one slot per animated thing. `obj.keyframe_insert("location", frame=1)` makes all of it. With `ad = obj.animation_data` and `anim_utils` from `bpy_extras`, read the curves: `anim_utils.action_get_channelbag_for_slot(ad.action, ad.action_slot).fcurves`. Make one, once the action is assigned: `action.fcurve_ensure_for_datablock(obj, "location", index=2)`. An action from elsewhere: `ad = obj.animation_data_create()`, `ad.action = action`, `ad.action_slot = ad.action_suitable_slots[0]`.

## In the background

Blender reads its arguments from left to right: the .blend, the option `python-exit-code` with 1 (without it a failed script looks like a success), the script, then two dashes and your own, which are in `sys.argv`.

A reset per file, `bpy.ops.wm.read_factory_settings(use_empty=True)`, keeps many files from filling the memory. It resets the preferences too: their add-ons and the GPU are off. `bpy.ops.wm.read_homefile(use_empty=True)` keeps them.

EEVEE needs a graphics card here too, on Windows also a screen. Without them use Cycles, which takes a GPU only if the preferences name it: `p = bpy.context.preferences.addons['cycles'].preferences`, `p.compute_device_type = 'OPTIX'` (or `'CUDA'`, `'HIP'`, `'METAL'`, `'ONEAPI'`), `p.refresh_devices()`, then `scene.cycles.device = 'GPU'`.

Python is 3.13 from 5.1 on and 3.11 before: compiled packages have to match.
