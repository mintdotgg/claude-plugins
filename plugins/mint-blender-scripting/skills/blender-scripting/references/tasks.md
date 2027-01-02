# Ten jobs

Meters and radians. `dg` is `bpy.context.evaluated_depsgraph_get()`. Operators are written without `bpy.ops.`.

## 1. An object from measurements
- **Way:** constants on top, one helper for a board: `bmesh.ops.create_cube(bm, size=1.0, matrix=Matrix.Translation(center) @ Matrix.Diagonal((*size, 1.0)))`. All boards in one bmesh, zero point at the foot.
- **Numbers:** boards 18 mm, a Bevel modifier of 1 to 2 mm with `limit_method = 'ANGLE'`.
- **Goes wrong:** the cube of the start scene stands in the same spot and hides it. Delete the cube first.

## 2. Scatter
- **Way:** `random.Random(seed)`, a ray from above with `scene.ray_cast(dg, origin, direction)`: hit, location, normal, index, object, matrix. Drop points closer than the minimum. `rock.copy()` shares the mesh: 1,000 stones, one mesh in memory.
- **Numbers:** scale 0.8 to 1.25, any turn around Z, tilt up to 10 degrees, 3 to 5 different models.
- **Goes wrong:** rays hit stones that already lie there. Cast all rays first, link afterward.

## 3. Batch import and export
- **Way:** in the background: for each file `wm.read_factory_settings(use_empty=True)`, import, clean, export. In the Text Editor leave the reset out, it drops their scene and the script: begin in an empty file, and after each export remove the new objects and purge (job 4).
- **In:** FBX with `wm.fbx_import`. It reads the ASCII and very old files that `import_scene.fbx` refuses.
- **Out:** `export_scene.gltf(..., export_format='GLB', use_selection=True, export_apply=True)` or `export_scene.fbx(..., use_selection=True, apply_scale_options='FBX_SCALE_ALL', add_leaf_bones=False)`, for Unreal with `mesh_smooth_type='FACE'`.
- **Smaller:** `image.scale(1024, 1024)` for each larger picture. `export_image_format='WEBP'` took a test chest from 3.8 to 0.9 MB, `export_draco_mesh_compression_enable=True` on top to 0.4. Only if the target reads it.
- **Goes wrong:** with nothing selected you still get `{'FINISHED'}` and a GLB of 130 bytes. Applying modifiers drops shape keys, and copies from geometry nodes are missing.

## 4. Cleaning a downloaded model
- **Way:** only `type == 'MESH'`, importers bring Empties too. Put position, turn and scale into the mesh: `m = obj.matrix_world.copy()`, `obj.parent = None`, `obj.data.transform(m, shape_keys=True)`, `obj.matrix_world = Matrix.Identity(4)`; if `m.determinant() < 0` also `obj.data.flip_normals()`. Then in a bmesh `remove_doubles` (distance: longest side / 10,000), delete points without faces, `recalc_face_normals`. Move the mesh so that it stands on 0. `Wood.001` becomes `Wood` with `copy.user_remap(original)`. Last `bpy.data.orphans_purge(do_recursive=True)`.
- **Goes wrong:** several objects share one mesh and it moves twice: `obj.data = obj.data.copy()` first. With an armature these steps tear the skin: leave parent and position alone. Rename in a loop over `list(bpy.data.objects)`, Blender re-sorts meanwhile.

## 5. LODs
- **Way:** `mod = obj.modifiers.new("LOD", 'DECIMATE')`, `mod.ratio = 0.5`, then a new mesh from the evaluated object.
- **Numbers:** 100, 50, 25 and 10 percent of the triangles. For an upper limit: ratio = limit / triangles. None for models under 500 triangles.
- **Names:** `Crate_LOD0`, `Crate_LOD1`: Unity makes its LOD Group from them. For one in the FBX itself put them under an Empty with the custom property `fbx_type` = `LodGroup`.
- **Goes wrong:** with an armature the pose gets baked in. Switch the Armature modifier off while you convert.

## 6. Unwrap and lightmap
- **Way:** object active and selected, Edit Mode, `mesh.select_all(action='SELECT')`, `uv.smart_project(angle_limit=math.radians(66), island_margin=0.02)`, back. For baked light a second set: `obj.data.uv_layers.new(name="Lightmap")`, make it active, `uv.lightmap_pack(PREF_CONTEXT='ALL_FACES', PREF_PACK_IN_ONE=False, PREF_MARGIN_DIV=1.0)`, make the first one active again.
- **Goes wrong:** `angle_limit=66` is taken as radians and ends at the maximum. The lightmap's default margin is a quarter of a pixel at 256, and light bleeds; 1.0 makes it 2.5. Engines go by number, not by name: the lightmap is set 1, after set 0.

## 7. Baking
- **Way:** engine Cycles. Each material of the low model gets an Image Texture node with the target image, `node.select = True`, `nodes.active = node`. High models selected, low one active: `object.bake(type='NORMAL', use_selected_to_active=True, cage_extrusion=0.02, max_ray_distance=0.05, margin=16)`. Pure color: `type='DIFFUSE', pass_filter={'COLOR'}`. Then `image.save(filepath=...)`.
- **Goes wrong:** metal bakes black as DIFFUSE, so set Metallic to 0 meanwhile. An image that already feeds the material gives a wrong picture and still `{'FINISHED'}`.

## 8. Turntable
- **Way:** an Empty in the middle of the bounding box, the camera as its child. Keys on `rotation_euler`, index 2, at frame 1 and at the last frame plus 1, both with `interpolation = 'LINEAR'`, so no frame comes twice.
- **Numbers:** lens 85, 15 degrees from above, distance = radius / sin(half the view angle of the shorter side) × 1.1, 120 frames at 30 per second.
- **Goes wrong:** `render.render()` without `write_still=True` saves nothing. With a turning camera the light seems to turn: for studio light turn the object.

## 9. One file per collection
- **Way:** `for c in scene.collection.children:` export with `collection=c.name`; GLB and FBX take it, nothing has to be selected. File name: `bpy.path.clean_name(c.name)`.
- **Goes wrong:** a crate at X = 5 arrives at X = 5. For GLB `collection_center_mode='CENTER_MASS'` in 5.3, `at_collection_center=True` before. It takes the average of the origins, height included.

## 10. Report on a folder
- **Way:** per file: MB, objects, triangles (`mesh.calc_loop_triangles()`, then `len(mesh.loop_triangles)`), materials, largest texture, size in meters, sets of UVs, open edges (`not e.is_manifold` in a bmesh), error text. Names inside a .blend without opening it: `bpy.data.libraries.load(path)`.
