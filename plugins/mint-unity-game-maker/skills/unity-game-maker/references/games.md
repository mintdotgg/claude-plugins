# Eight kinds of 3D games

One unit is a meter. A person is 1.8 high, a door 2.1, a car 4.5 long. Gravity is 9.81, which feels slow in a game about jumping: 20 to 25 is usual there. The starting speed for a jump is the square root of (2 × gravity × height): with gravity 20 and a jump of 1.4 m, that is 7.5 m per second. Numbers are a start, change them while playing.

## First person
- **Loop:** look, go, use something.
- **Parts:** a CharacterController 1.8 high, the camera at 1.6, a ray of 2.5 m from its middle for using things.
- **First:** walk, look, one door that opens.
- **Numbers:** 4 m a second, 6.5 running, field of view 70, up and down only to 89 degrees.
- **Goes wrong:** the body turns left and right, only the camera turns up and down. And mouse movement is not multiplied by the time of a frame.

## Third person
- **Loop:** go, jump, collect, hit.
- **Parts:** a CharacterController, the model as a child, a Cinemachine camera that follows a point at the height of the chest.
- **First:** run relative to the camera; the model turns to where it goes within 0.12 s.
- **Numbers:** 6 m a second, a jump of 1.4 m.
- **Goes wrong:** the animation moves the figure as well. **Apply Root Motion** off, if the script does it.

## Endless runner
- **Loop:** dodge, collect, get further than yesterday.
- **First:** three lanes, one obstacle, one coin, a number for the distance.
- **Numbers:** lanes 2.5 m apart, a change in 0.15 s, 10 m a second at the start and 0.1 more each second up to 25. There is always one lane that is free.
- **Parts:** the world comes toward the player, who stays near zero. Ten pieces of road: when one is behind the player, move it to the far end instead of making a new one.

## Racing
- **Loop:** drive, take the corner well, beat your own time.
- **First:** a flat ring, one car as a single Rigidbody that is pushed forward and turned, with much grip sideways. That drives better than four WheelColliders on the first day.
- **Numbers:** 25 m a second at the top, a lap of 45 s, the road 10 m wide, eight triggers in order as checkpoints.
- **Goes wrong:** it tips over. Put the center of mass half a meter lower.

## Tower defense
- **Loop:** place, a wave comes, earn, improve.
- **First:** five points as a path, one enemy that walks along them, one tower that shoots at the one who is furthest.
- **Numbers:** a grid of 2 m, 15 waves, enemy health times 1.25 with each wave, a pause of 8 s. A tower pays for itself in 12 enemies.
- **Parts:** a ScriptableObject for each kind of tower and enemy. So you balance the numbers in the Inspector and not in the code.

## Survivors (the figure shoots by itself)
- **Loop:** move, collect, choose one of three improvements.
- **First:** one enemy that runs at you, one weapon that fires every second, a level at five crystals.
- **Numbers:** 15 minutes at most. 20 enemies in the first minute, 200 at the end. An improvement after 20 s, then later each time.
- **Parts:** enemies and shots come from a pool. 200 enemies don't each need a NavMeshAgent: straight toward the player and a little away from each other is enough.

## Puzzle in rooms
- **Loop:** see, try, understand, next room.
- **First:** one room, one plate that opens a door, one box to push.
- **Numbers:** ten rooms. One new idea every third room: shown alone, then used, then turned around.
- **Goes wrong:** the player can get stuck. A button for "again" that takes half a second.

## Small game for the phone
- **Loop:** one thumb, one minute, once more.
- **First:** tap is the only control. A tower that one stacks, a ball that one aims.
- **Numbers:** a round of 30 to 60 s, playing again two seconds after losing. 60 frames per second, which you have to ask for: phones run at 30 until a script sets `Application.targetFrameRate` to 60. About 100,000 triangles in view.
- **Parts:** the safe area of the screen, a button as large as a thumb, sound that can be switched off.
