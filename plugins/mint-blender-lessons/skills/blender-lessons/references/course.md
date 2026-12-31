# Thirty objects in four weeks

One object a day, 20 to 40 minutes. Behind the name: what one practices, the size in meters where the original has its real one (width x depth x height), the way, and **look:** what to compare. The way is one way, not the only one. Whoever finishes earlier does the same object again without looking; that is where it sticks.

Contents: Week 1 boxes · Week 2 round things · Week 3 details and clean surfaces · Week 4 plants, animals, a scene · By wish

**Before day 1, look around.** Hold the middle mouse button and move: you walk around the cube. With **Shift** the view slides, the wheel goes nearer and farther. On a trackpad two fingers do it (with **Shift** they slide, a pinch zooms). Lost? View > Frame All (**Home**).

**The keys for day 1,** no more: **Shift A** add · **G** move, **S** scale, then **X**, **Y** or **Z** for one direction and a number (S Z 2) · **Shift D** copy · **N** the sidebar with the sizes · **Ctrl A** apply the scale · **Ctrl J** join · **Ctrl Z** undo · **Ctrl S** save, often.

**What stops everybody on the first day:** a click or **Enter** lets go of what you're moving. **Esc** takes the movement back, but after Shift D the copy stays, exactly inside the original: Ctrl Z. A new object is 2 meters large and lies at the 3D cursor, the red and white ring.

From day 2 on, each when it is needed: **R** turn · **Tab** in and out of Edit Mode · **1 2 3** points, edges, faces · **E** extrude · **I** inset · **Ctrl R** loop cut · **Ctrl B** bevel.

## Week 1: boxes

1. **Table** `simple-wooden-table` · 1.13 x 0.71 x 0.80 · *Scale and numbers.* Cube, in the sidebar (N) type the size of the top, **Ctrl A > Scale**. One leg from a second cube, three copies with Shift D and X or Y. Join with Ctrl J. **look:** the legs end exactly at the edge of the top, and nothing sticks through it.
2. **Bench** `red-painted-wooden-bench` · 1.16 x 0.50 x 0.89 · *Many equal parts.* One board, Bevel of a few millimeters on all edges, copies with Alt D: change one, all change. **look:** the gaps between the boards are even; the back leans a little.
3. **Crate** `dovetail-wooden-crate` · *Inset and loops.* Cube, Ctrl R for the boards, bevel the loops narrowly and push the narrow faces in with **Alt E > Extrude Faces Along Normals**. **look:** the grooves have the same depth on all sides.
4. **Filing cabinet** `wooden-filing-cabinet` · 1.72 x 1.01 x 1.09 · *Extrude and repeat.* Loops divide the front into six, I with I again for each face by itself, E inward. One handle, five copies. **look:** the six drawers are the same size; one of them is a little open, do that, too.
5. **Ladder** `wooden-step-ladder` · *Array modifier.* One step, Array with an offset in Z and a little in Y, so that the steps stay level while the ladder leans. Two rails in the same slant, then the legs at the back. **look:** the first and the last step sit equally far from the ends.
6. **Barn** `low-poly-red-barn` · *Shape by moving edges.* Cube, one loop along the middle of the roof, G Z up. Inset for the gate. As few faces as you can. **look:** the silhouette from the front. A barn with 50 faces beats one with 5,000.
7. **Bookshelf** `worn-wooden-bookshelf` · 1.37 x 0.58 x 2.06 · *Solidify, and the week again.* Only planes, thickness by the Solidify modifier. Fill one board with books: one cube, twenty copies, each a little different. **look:** the shelves have a thickness that one believes.

## Week 2: round things

8. **Plate** `carved-wooden-plate` · 0.27 across, 0.04 high · *Cylinder with rings.* Cylinder with 32 sides, top face I, then G Z down, again, again. Shade Smooth. **look:** from the side: the rim is thin and rises.
9. **Vase** `white-ceramic-vase` · 0.20 across, 0.40 high · *Turn a line.* Draw half of the outline as points in the front view, Screw modifier, Solidify, Subdivision Surface. **look:** hold the outline against the original in the front view (numpad 1).
10. **Barrel** `oak-storage-barrel` · 0.32 across, 0.39 high · *Loops and scaling.* Cylinder, three loops, the middle one S wider, the others three quarters as much. Hoops: **Ctrl B** makes a band of each loop; select its faces, Shift D, P, Solidify. **look:** the belly is highest in the middle, and the hoops follow it.
11. **Bucket** `wooden-bucket` · 0.37 across · *Hollow inside.* Cylinder without a lid, S for the narrow bottom, Solidify inward. Handle from a curve: Bezier, in its settings Bevel depth. **look:** from above one sees the thickness of the wall.
12. **Pan** `brass-pan` · *Round and straight together.* The bowl like the plate; for the handle select two faces of the rim, E, make them smaller step by step. **look:** the place where the handle leaves the bowl: no dent, no hole.
13. **Tire** `old-tire` · 0.60 across, 0.17 wide · *Array around a circle.* One piece of the tread, its origin in the middle of the wheel. In Blender 5 the Array modifier has a circle as its shape. Before that, or with *Array (Legacy)*: *Object Offset* on, *Relative Offset* off, the object an Empty in the middle that is turned by 360 divided by the number of pieces; apply the scale of both first, or it runs off as a spiral. **look:** the last piece meets the first.
14. **Teapot** `floral-porcelain-teapot` · *Bridge.* Body from a sphere, spout and handle by extruding along the way, the end to the body with **Ctrl E > Bridge Edge Loops** (both sides the same number of points). **look:** the spout is as high as the lid, or the tea runs out.

## Week 3: details and clean surfaces

15. **Hammer** `cross-pein-hammer` · 0.10 x 0.02 x 0.30 · *Two materials, one form.* Head and handle apart. Bevel on every edge of the head: nothing made of metal has a perfectly sharp edge. **look:** light runs along the edges.
16. **Gear** `gear-cog` · *Select by pattern.* Cylinder with 32 sides, select the ring of faces, then every second pair (Select > Checker Deselect, 2 deselected, 2 selected), **Alt E > Extrude Faces Along Normals**: eight teeth. **look:** the teeth taper a little.
17. **Clock** `modern-wall-clock` · 0.32 across, 0.05 deep · *Text and copies around a center.* Rim, glass, hands; the strokes as twelve copies around the middle, as on day 13. The original shows ten past ten: do so. **look:** the stroke at three stands exactly at three.
18. **Lighter** `vintage-lighter` · 0.08 x 0.01 x 0.07, open · *Bevel and Boolean.* Body with rounded corners, lid as a copy, holes in the chimney with Boolean from small cylinders. **look:** no dark stains around the holes; if there are, see `fixes.md`.
19. **Flashlight** `small-yellow-torch` · 0.10 x 0.23 x 0.06 · *Grooves.* Loops, bevel, every second one inward. A switch as a part of its own. **look:** the grooves catch the light evenly.
20. **Desk lamp** `clamp-desk-lamp` · *Joints.* Each part has its origin where it turns (**Shift S > Cursor to Selected**, then Tab, right click > Set Origin > Origin to 3D Cursor), then Parent (Ctrl P). Cable from a curve. **look:** turn the upper arm: the lamp comes along.
21. **Gamepad** `retro-gamepad` · *Clean surface with Subdivision.* Half of it with Mirror, few faces, loops near the edges that should stay tight. **look:** turn on the Matcap with stripes: the lines must run without a bump.
22. **Television** `retro-crt-tv` · 0.40 x 0.35 x 0.41 · *A curved surface in a flat frame.* The glass is part of a big sphere. Slots by Array. First materials: glass, plastic, metal, each by color and roughness, metal also with Metallic at 1. **look:** the glass is the only thing that reflects sharply.

## Week 4: plants, animals, a scene

23. **Pine tree** `low-poly-game-pine-tree` · *Style by leaving out.* Three cones, a trunk, some points moved by hand. Under 250 triangles. **look:** no two sides alike.
24. **Boulder** `brown-karoo-boulder` · 2.4 x 3.1 x 1.5 · *Chance.* Icosphere, Displace with a cloud texture, then S in one direction. Flatten the bottom. **look:** it lies, it does not hover.
25. **Apple** `ripe-red-apple` · 0.10 across, 0.09 high · *Soft moves.* Sphere, proportional editing (O): push in the top, pull down five soft bumps at the bottom. **look:** it is not round. No apple is.
26. **Rubber duck** `rubber-duck` · *Two spheres become one.* Body and head joined with a Boolean or the Remesh modifier, smoothed in Sculpt Mode, beak as a part of its own. **look:** the neck has no crease.
27. **Pig** `low-poly-farm-pig` · *An animal from a box.* Mirror, cube, extrude legs, head and snout. 562 triangles are enough for the original. **look:** from the side first, then from the front, then the rest.
28. **Fox** `low-poly-red-fox` · *The same with character.* Take the pig's way, then only move points: narrower snout, higher legs, the tail. **look:** cover the color: is it still a fox?
29. **Robot** `low-poly-humanoid-robot` · *Parts that move.* Simple forms, joints as on day 20, or a first Armature. One pose that says something. **look:** it stands on its feet: the weight is above them.
30. **A scene from what you have made.** Table, vase, apple, lamp. One light from the side, a weak one from behind, a camera with 50 mm at the height of the table, a background without distraction. **look:** make the picture small like a stamp: does one see at once what it is about?

## By wish

Six with their way. For the others say plainly that the way is your own, and keep it to six steps.

- **Snowman** `snowman-with-top-hat` · 1.6 high with his hat. Sphere, 0.9 in all three Dimensions, G Z 0.45. Head: Shift D, Z 0.65, then S 0.6. Nose: a Cone, S 0.05, R X 90, to the front of the head. Hat: two cylinders, a wide flat one and a narrow tall one. Shade Smooth for the balls. **look:** the head sinks a little into the belly.
- **Sword** `estoc-sword` · 1.1 long. Cube, 0.05 x 0.01 x 0.85. Ctrl R one loop along the middle of the wide side. Select the two narrow long faces, S Y 0, then A, M > By Distance: now it has two edges. Tip: top face E Z 0.1, M > At Center. A cube as the guard, a cylinder as the grip, a ball at the end. **look:** wide from the front, thin from the side.
- **Chair** `school-chair` · seat 0.45 high, 0.40 x 0.40. A flat cube as the seat, one leg 0.04 x 0.04 x 0.43, three copies. The back: copies of the two rear legs moved up, two boards between them, everything leaned back a little with R X. Bevel modifier 3 mm. **look:** the legs end at one height.
- **Treasure chest** `treasure-chest` · 0.8 x 0.5 x 0.5. Cube, top face I, then E down. Lid: a cylinder lying along the box (R Y 90), its lower half deleted, the opening filled with F. Metal bands: Ctrl R near the ends, Ctrl B, Alt E > Extrude Faces Along Normals. **look:** the lid is exactly as deep as the box.
- **Mushroom** `mushroom-king` · 0.12 high. Sphere, lower half deleted, the open edge selected, F, then I and G Z a little up. Stem: a cylinder, one loop in the middle, S 0.8. **look:** the cap hangs over the stem all around.
- **Wheel** `wagon-wheel` · 1.0 across. Cylinder with 32 sides, both round faces I, then Ctrl E > Bridge Edge Loops: a ring. A small cylinder as the hub. One spoke from a cube with its origin in the middle of the wheel, then Alt D, R Y 45, Enter, and Shift R six times. **look:** eight spokes, equally far apart.

More, only to look at and to choose from:


- **Furniture and rooms:** `school-chair`, `round-wooden-stool`, `gothic-four-poster-bed`, `victorian-sofa` (hard: cushions with Subdivision and proportional editing), `metal-office-desk`
- **Things for games, few triangles:** `wagon-wheel` (192), `gear-cog` (160), `medieval-castle-gate` (2,040), `treasure-chest`, `pirate-rowboat`, `low-poly-game-oak-tree` (196)
- **Weapons and armor:** `medieval-dagger`, `wooden-kite-shield`, `estoc-sword`, `golden-knight-armor`
- **Clean hard surfaces:** `red-metal-jerrycan`, `red-fire-extinguisher`, `vintage-slr-camera`, `street-fire-hydrant`, `industrial-robotic-arm`
- **Figures:** `snowman-with-top-hat`, `mushroom-king`, `low-poly-knight-character`, `shark-pirate`
- **Sculpting, look and learn:** `classical-marble-portrait-bust`, `lion-head-sculpture`, `sculpted-forearm-hand-cast`, `triceratops-dinosaur-skeleton`: scans of real works
- **Food:** `lemon`, `croissant`, `strawberry-chocolate-cake`, `taco`
- **Buildings:** `low-poly-farm-windmill`, `medieval-bell-tower`, `medieval-fantasy-inn`
