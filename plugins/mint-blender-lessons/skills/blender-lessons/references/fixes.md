# When something goes wrong

What they see, why, and what to press. Ask for a screenshot of the whole window if it is not clear: the mode at the top left, the selected object and the modifiers say most of it.

Contents: Moving and selecting · Shape · Shading · Modifiers · Materials, light, picture · In and out · Which version

## Moving and selecting

| What they see | Why | What to do |
| --- | --- | --- |
| A key does nothing, or something else | The mouse is not over the 3D view, or the wrong mode | Move the mouse into the view. Tab. Look at the top left: Object Mode or Edit Mode |
| Only the front is selected | One selects only what one sees | **Alt Z** for X-ray, then select again |
| Everything has vanished | Far away, hidden, or in local view | **Home** shows all, numpad **.** the selected thing, **Alt H** what was hidden, **/** on the numpad leaves local view |
| It turns around a strange point | The origin is somewhere else | Right click > Set Origin > Origin to Geometry |
| Two objects do not fall under Tab together | In Edit Mode only the selected ones are open | Select both in Object Mode, then Tab |
| Neighbors move along | Proportional editing is on | **O** |
| No numpad on the laptop | | Preferences > Input > Emulate Numpad (but then 1 2 3 no longer choose points, edges, faces), or the colored axes at the top right |

## Shape

| What they see | Why | What to do |
| --- | --- | --- |
| Bevel or inset is wider on one side | The scale of the object is not applied: under **N** it does not say 1.000 three times | **Ctrl Z** until the bevel is gone (a Bevel modifier may stay), Object Mode, **Ctrl A > Scale**, bevel again. A bevel that is already there does not get even by itself |
| The same, and the scale is 1.000 | The bevel slides along the edges next to it | In the panel at the bottom left, right after the bevel, switch off *Loop Slide*. Still uneven: ask for a screenshot of the whole window |
| A face lies twice, edges flicker | Extruded and broken off: the new points stay | In Edit Mode **A**, then **M > By Distance** |
| Ctrl R makes no loop | A loop runs only through faces with four corners | Look for a triangle or a face with five corners on the way |
| F fills with a face full of dents | Too many corners in one face that is not flat | Fill in pieces of four, or **Ctrl F > Grid Fill** |
| A hole that nobody finds | | Select > Select All by Trait > Non Manifold |
| Faces seem to be missing, or with *Face Orientation* on they are red | Normals point the wrong way | **A**, **Shift N** |

## Shading

| What they see | Why | What to do |
| --- | --- | --- |
| Dark stains on a smooth surface | Long thin triangles, or a face with many corners beside a curve | A bevel or one loop close to the edge; keep the faces around holes square |
| Everything soft like soap | Shade Smooth without edges | Right click > Shade Auto Smooth. Up to version 4.0: Object Data > Normals > Auto Smooth |
| Subdivision makes a ball of the box | No loops near the edges | Two loops close to every edge that should stay, or bevel first |
| Star with a pinch | Many edges meet in one point | Move it to a flat place |

## Modifiers

| What they see | Why | What to do |
| --- | --- | --- |
| Mirror leaves a gap or overlaps | The origin is not in the middle, clipping is off | Origin into the middle, switch on Clipping |
| Array flies away as a spiral | Scale of the object or of the Empty not applied, or Relative Offset still on | Ctrl A > Scale for both, only Object Offset. In Blender 5 that is *Array (Legacy)*; the new one has a circle as its shape |
| Boolean does nothing or tears holes | Faces lie exactly on each other, or a body is open | Move the cutter by a hair, look for Non Manifold, try the other solver |
| Solidify is thick here and thin there | Scale | Ctrl A > Scale, switch on Even Thickness |
| The order changes the result | They work from top to bottom | Mirror, then Bevel, then Subdivision is a good beginning |

## Materials, light, picture

| What they see | Why | What to do |
| --- | --- | --- |
| Everything pink | The picture file of a material is missing | File > External Data > Find Missing Files |
| The picture is black | No light, or the camera is inside something | Add a light, numpad **0** |
| The picture shows something else than the view | Objects are hidden for the render, or the camera stands elsewhere | The camera sign in the outliner. **Ctrl Alt numpad 0** puts the camera where you look from |
| Metal looks like gray plastic | Metallic stands at 0, or it has nothing to reflect | Metallic to 1; World > Color > Environment Texture, or one large area light |
| Grain | Too few samples | More samples, denoise on |

## In and out

- **Take the original into Blender:** the object's page on mint.gg has the GLB. File > Import > glTF 2.0, put it beside your own, turn on Viewport Overlays > Wireframe: there one sees how somebody else has solved it. It is CC0, it may be used for anything.
- **For a game engine:** Ctrl A > Rotation & Scale, normals outward, one object per thing with its origin at the foot. Export as glTF or FBX with *Apply Modifiers*. Unity and Unreal want their own axes; the export window has a field for each.
- **For a 3D print:** closed body (Non Manifold finds nothing), walls of at least 1.2 mm, export as STL with *Selection Only* and, if you have modeled in meters, Scale 1000 in the export window, because the slicer reads millimeters (3MF needs an extension).
- **It arrives a hundred times too large or too small:** the units. Do not scale by eye; type the size you want in the sidebar and apply it.

## Which version

Keys are the same since 2.8. What moved: *Auto Smooth* became a command in 4.1, the inputs of Principled BSDF were grouped in 4.0, and the list of modifiers got submenus. If a name is not where you say, ask for the version (it stands at the bottom right or on the splash screen), and let them look with **F3** and the first letters of the command.
