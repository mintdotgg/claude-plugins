# Eight kinds of games in Unreal

One unit is a centimeter, a person is 180. Epic's sizes for gray boxes: door 100 to 150 wide and 200 high, hall 200 to 300 wide and 300 to 400 high, walls 10 to 30 thick, all of it × 1.5 for a third-person camera. A jump is **Jump Z Velocity**² ÷ (1960 × **Gravity Scale**) high: the template's 500 gives 128, and at 500 a second 500 wide.

Never used Unreal? The template **Intro To Unreal** in 5.9 shows moving around and placing things. Else take the template under **Games** and its **Variant**. Gray boxes are in `LevelPrototyping`; `SM_Cube` is 1 m.

## Third-person adventure
- **Template:** Third Person, **Combat**: combos, enemies, health bars.
- **Loop:** go, find, fight, get further.
- **First:** five gray rooms, one enemy, one key, one door. Through the door you win.
- **Numbers:** Combat walks 400 a second; an enemy 350, so you can get away. You have 5 hit points, enemies 3, a hit takes 1.
- **Goes wrong:** the camera jumps forward at every lamp post. Small things: **Collision Presets** Custom, **Camera** on **Ignore**.

## First-person shooter or horror
- **Template:** First Person, **Arena Shooter** (weapons, ammo, enemies) or **Survival Horror** (flashlight, sprint, dark level).
- **Loop:** aim, shoot, move on. Or search in the dark while something searches for you.
- **First:** 40 × 40 m, one weapon, one enemy. Or a corridor, three rooms, a key, a door, a sound.
- **Numbers:** shooter 600 a second, an enemy takes 3 hits, the player 8. Horror 250, sprint 600 for 3 s, ten minutes in all, the first scare after minute 2.
- **Parts:** the hunter has four states: wanders, heard something, follows, lost you. **AI Perception** on its AI Controller, with **AI Sight** and **AI Hearing**.
- **Goes wrong:** it never sees the player: check **Detect Neutrals** in **AI Sight**. The dark isn't dark: auto exposure, see `fixes.md`.

## Racing with Chaos Vehicles
- **Template:** Vehicle, **Time Trial**: gates, lap, best time. **Offroad** for hills.
- **Loop:** drive, beat your own time.
- **First:** your own ring with the gates of `Lvl_Timetrial`. Leave the car as it is until the ring is fun.
- **Numbers:** road 12 m wide, 8 to 12 gates in order, a lap of 45 to 60 s (1.4 to 1.8 km at 110 km/h).
- **Your own car:** the template's cars are Static Meshes on an empty skeleton. Swap the meshes, the physics stays. From zero it takes a skeleton with wheel bones, wheel Blueprints and an Animation Blueprint: several evenings.
- **Goes wrong:** wheels float or sink: **Wheel Radius** is half the height of the wheel. It tips over: **Enable Center of Mass Override**. Its Z is a height, not an offset: Epic's offroad car has 75, try 50.

## Survival and crafting
- **Template:** Third or First Person, no variant.
- **Loop:** gather, build, get through the night.
- **First:** a tree that gives wood, a campfire for 5 wood, one bar that falls.
- **Numbers:** day 8 minutes, night 3, hungry after 10. 3 hits per tree, the first tool after 2 minutes, 12 recipes, 16 slots, ground 200 × 200 m.
- **Parts:** a **Data Table** for items and one for recipes, which you write as CSV with `Name` as the first column. The inventory is an **Actor Component** with an array of name and count, so chests can have one, too.
- **Goes wrong:** the map. A **Basic** level is enough, **Open World** is ten times the work.

## Platformer
- **Template:** Third Person, **Platforming** (dash, wall jump, double jump) or **Side Scroller**.
- **Loop:** jump, land, reach the next one.
- **First:** seven platforms, a pit, a flag.
- **Numbers:** gaps of two thirds of what a jump carries. Platforming has 750 a second, **Gravity Scale** 2.5, **Jump Z Velocity** 350 held for up to 0.4 s, **Air Control** 1 and 0.16 s of grace after the edge: about 160 high and 680 wide.
- **Parts:** a box under everything that sends you back to the last flag, and a round shadow that shows where you land.

## Tower defense and top-down
- **Template:** Top Down, **Twin Stick** (waves, score) for shooting, **Strategy** (select units, camera from above) for troops and towers.
- **Loop:** place, a wave comes, earn, improve.
- **First:** a path, one enemy on it, one tower that shoots whoever is furthest along.
- **Numbers:** fields of 200, enemies 300 a second, 15 waves, health × 1.25 each, 8 s between them. A tower pays for itself in 12 enemies.
- **Parts:** the path is an Actor with a **Spline**. The enemy adds speed × **Delta Seconds** to `Distance` and asks `Get Location at Distance Along Spline` (Coordinate Space = World).
- **Goes wrong:** 100 Characters are slow, plain Actors will do. Towers look for targets by timer, every 0.2 s.

## Architecture to walk through
- **Template:** First Person, or **Archvis** under Architecture for its light.
- **Loop:** enter, look, change something, decide.
- **First:** one room in real size, daylight, a door.
- **Numbers:** eyes at 165, 150 a second. **Capsule Radius** 25: a real door is 80 to 90 wide, the template's player 68.
- **Parts:** plans from Revit, SketchUp, Rhino, 3ds Max or Archicad come in through **Datasmith**, with the exporter for your Unreal version. Another floor or wall color: `Set Material`.
- **Goes wrong:** light in the corners. Lumen wants walls 10 thick or more, and walls, floor and ceiling as separate meshes.

## Small co-op
- **Template:** Third Person, 2 to 4 people, one of them hosts.
- **Loop:** do together what nobody can do alone.
- **First:** a door with two plates to stand on. From the first evening with two windows: arrow beside **Play**, **Number of Players** 2, **Play As Listen Server**.
- **Parts:** the server decides. A key press travels as a Custom Event with **Run on Server**. The door has **Replicates** on and a variable `Open` with **RepNotify**, whose `OnRep` function moves it, for latecomers, too.
- **Goes wrong:** only the host can open the door. The event belongs in the Character. In the door it never arrives, because the player doesn't own the door.
