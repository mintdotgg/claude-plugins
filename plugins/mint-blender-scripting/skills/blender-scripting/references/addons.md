# An add-on today

Since 4.2 an add-on is an **extension**: a folder with `blender_manifest.toml` and `__init__.py`. `bl_info` is the old form, leave it out.

Begin in the Text Editor: one file with the operator, the panel and at the end `if __name__ == "__main__": register()`. After **Run Script** the tab is in the sidebar, until Blender closes. Make the folder when the button does what it should.

## The manifest

- Needed: `schema_version = "1.0.0"`, `id = "batch_exporter"` (letters, digits, single underscores), `version = "1.0.0"`, `name`, `tagline`, `maintainer`, `type = "add-on"`, `blender_version_min = "4.5.0"` (three numbers, the oldest version you tested), `license = ["SPDX:GPL-3.0-or-later"]`.
- `tagline` has at most 64 characters and ends without a period.
- What it touches goes under `[permissions]` at the end of the file, each with a reason of the same form: `files = "Write exported models to a folder"`. The keys are `files`, `network`, `clipboard`, `camera`, `microphone`.
- Optional: `website`, `tags`, `copyright`, `platforms`, `wheels`.

## The code

- **Settings:** a `PropertyGroup` with a colon, `count: IntProperty(default=3, min=1)`. An equals sign gives `_PropertyDeferred` instead of a number. Hang it on the scene, then the values are saved with the file: `bpy.types.Scene.batch = PointerProperty(type=BATCH_PG_settings)`. A group used in a list needs its own `name: StringProperty()`, because from 5.3 the inherited name can't be written.
- **Operator:** class `BATCH_OT_export`, `bl_idname = "batch.export"` (lower case, one dot), `bl_label`, `bl_options = {'REGISTER', 'UNDO'}`. The docstring is the tooltip. `poll` says whether it can run, and why not: `cls.poll_message_set("Select a mesh first")`. `execute` ends with `self.report({'INFO'}, "12 files written")` and `return {'FINISHED'}`, or `{'CANCELLED'}` before it has changed anything.
- **Panel:** class `BATCH_PT_main`, `bl_space_type = 'VIEW_3D'`, `bl_region_type = 'UI'`, `bl_category = "Batch"`. That is a tab in the sidebar (**N**). `draw` only draws: `self.layout.prop(context.scene.batch, "count")`, `self.layout.operator("batch.export")`. It runs at every redraw, so no searching through files there, and writing data raises an error.
- **Register:** in `register` the classes in order, the settings group first, then the pointer. In `unregister` the other way round: `del bpy.types.Scene.batch`, then the classes, last one first. `bpy.context.scene` and `bpy.data.objects` don't exist while Blender registers.

## Undo

`'UNDO'` makes one step of the whole operator. In the box at the bottom left (**Adjust Last Operation**) people change its properties, and Blender runs `execute` again from the state before. So the same properties must give the same result: make the random seed a property, count nothing up, keep no objects in the class.

## A long job

Blender stands still while a script runs. Up to about 30 seconds, show the progress at the pointer: `wm = context.window_manager`, `wm.progress_begin(0, n)`, `wm.progress_update(i)`, `wm.progress_end()`. Longer jobs go to a second Blender in the background (its program is in `bpy.app.binary_path`), or into a modal operator with a timer that does one file per step. Threads that touch `bpy` crash it.

## Paths, network, packages

- Own files: `bpy.utils.extension_path_user(__package__, path="", create=True)`. The add-on's own folder can be read-only, and an update replaces it.
- Preferences: an `AddonPreferences` with `bl_idname = __package__`, read through `context.preferences.addons[__package__].preferences`. Don't type the name: inside Blender it's `bl_ext.user_default.batch_exporter`.
- Own modules by relative import: `from . import export`.
- Network only while `bpy.app.online_access` is True, and with the permission in the manifest.
- Other packages come as wheels in the folder `wheels`, listed in the manifest. Fetch none when the add-on runs.

## Translations

`bpy.app.translations.register(__package__, {"de_DE": {("*", "Count"): "Anzahl", ("Operator", "Export"): "Exportieren"}})` in `register`, `unregister(__package__)` on the way back. `"*"` is the usual context, the labels of operators are in `"Operator"`.

## Test and share

1. Zip the folder. **Edit, Preferences, Get Extensions**, the arrow at the top right, **Install from Disk**.
2. While you work on it, use a link instead of a zip. **Repositories** (left of that arrow), the plus, **Add Local Repository**, under **Advanced** a **Custom Directory** outside Blender's own folders. Put a link to your folder into it, named exactly like the `id`, or Blender skips it. Then the arrow, **Refresh Local**, and switch it on under **Add-ons**.
   - After a change: Blender icon, **System, Reload Scripts**. The `__init__` has to reload its submodules itself with `importlib.reload`.
   - **Uninstall** can delete your own folder through the link, above all on Windows. Keep a copy.
3. Try what people do: an empty scene, nothing selected, Edit Mode, undo and redo, off and on again, a second file.
4. Blender's own extension tool checks the folder and builds the zip. The words for it are in the manual, page Extensions Command Line Arguments.
5. To share it on Blender's extensions platform: the code under GPL 3 or later, pictures and other assets in it under CC0, no "Blender" in the name. People review it. They refuse hidden code, packages fetched at run time, an updater of its own, changes to `sys.path`, network without the check above, and functions that need a purchase, a key or a sign-up.
