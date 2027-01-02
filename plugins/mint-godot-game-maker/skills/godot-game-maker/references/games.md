# Eight kinds of 3D games

One unit is a meter. A person is 1.8 high, a door 2.1, a step at most 0.3. Put an invisible ramp over stairs, because CharacterBody3D doesn't climb steps by itself. With gravity 9.8 a jump speed of 4.5 rises 1 m and lasts 0.9 s; at 5 m a second that carries 4.5 m. For a game that feels quick take gravity 20 and jump speed 8.5: 1.8 m high, 0.85 s. Numbers are a start, change them while playing.

## First person
- **Loop:** look, go, use something.
- **Scenes:** Player (CharacterBody3D, a capsule 1.8 high, a Node3D for the head at 1.6 with the Camera3D in it, a RayCast3D of 2.5 m in the camera for using things), Level, Door, Key.
- **First:** walk, look with the mouse, one door that opens with E.
- **Numbers:** 4 m a second walking, 6.5 running, field of view 75, mouse 0.002 per pixel. Up and down only to 89 degrees.
- **Goes wrong:** the body turns left and right, only the head turns up and down. If one node does both, the picture tilts sideways.

## Third person
- **Loop:** go, jump, collect, hit.
- **Scenes:** Player with a model in a node of its own, a SpringArm3D of 4 m with the camera at its end, Enemy, Level.
- **First:** run relative to the camera, and the model turns to where it goes.
- **Numbers:** 6 m a second, turning in 0.15 s, the camera 0.3 above the shoulder.
- **Goes wrong:** the spring arm hits the player itself. Set the spring arm's **Collision Mask** to the world only, or call `add_excluded_object` with the player's `get_rid()`. The camera is a direct child of the arm.

## Platformer
- **Loop:** jump, land, reach the next platform.
- **First:** five platforms, one pit, one flag.
- **Numbers:** gaps of two thirds of what a jump carries. 0.1 s after the edge one may still jump, and a press 0.1 s before landing counts. These two make the difference between unfair and good.
- **Parts:** AnimatableBody3D for platforms that move (they carry the player), coins with Area3D, checkpoints, a shadow right under the player so that one sees where one lands.

## Racing
- **Loop:** drive, take the corner well, beat your own time.
- **First:** a flat ring and one car that is a simple body: speed forward, turning only while it moves. That drives better than most physics.
- **Numbers:** 25 m a second at the top, there in 3 s; a lap of 45 s; the road 10 m wide; eight Area3D in order as checkpoints.
- **Later:** VehicleBody3D, if they want real springs. Put the center of mass 0.3 under the middle, or it tips over.

## Tower defense
- **Loop:** place, a wave comes, earn, improve.
- **First:** a Path3D, one enemy on a PathFollow3D with **Loop** off, and one tower that turns to the nearest enemy in its Area3D. Give the enemy an Area3D with a shape of its own, or the tower can't see it, and use `area_entered`.
- **Numbers:** a grid of 2 m, 15 waves, health times 1.25 for each, a pause of 8 s. A tower pays for itself in 12 enemies.
- **Parts:** each tower is a Resource with range, damage, fire rate and price, and one scene that reads it.

## Survival
- **Loop:** gather, build, get through the night.
- **First:** one tree to cut, one fire to light, one bar that falls.
- **Numbers:** a day of 8 minutes, a night of 3. Hunger from full to empty in 10. Three bars at most.
- **Parts:** an inventory as an array of Resources, things in the world that become items, a DirectionalLight3D that goes around.

## Horror
- **Loop:** look for something in the dark while something looks for you.
- **First:** a corridor, three rooms, a flashlight (SpotLight3D), a key, a door, a sound.
- **Numbers:** ten minutes in all. The first scare not before the second minute. Fog so thick that one sees 12 m.
- **Parts:** the thing that follows has four states: wanders, has heard something, follows, has lost you. NavigationAgent3D finds the way. AudioStreamPlayer3D lets one hear where it is, before one sees it.

## Shooter from above
- **Loop:** move with one hand, aim with the other, survive.
- **First:** a room, a player, one kind of enemy that runs at you.
- **Numbers:** the camera 12 m above, tilted by 60 degrees; 7 m a second; shots 30 m a second; the first wave five enemies, each two more.
- **Parts:** the place under the mouse comes from a ray of the camera onto a plane at the height of the player. Shots are Area3D and remove themselves after 2 s.
