# Eight kinds of islands

Epic's sizes in cm: a tile is 512 wide and 384 high, a player 192 tall, low cover 96, high cover 288 or more, a corridor 512 wide. With a jump and a pull-up a player reaches 520, so a wall that stops everybody is 640 high or has a **Barrier**. Epic names no widest jump: put down gaps of half a tile to two tiles, jump them, and use three quarters of what always works. All other numbers are a start.

Finished ones to take apart are in the Project Browser under **Feature Examples**: My First Island, Parkour, Prop Hunt, Gunfight, Speedway Race, Stronghold, Alpha Tycoon (Scene Graph).

## Parkour and deathrun
- **Loop:** jump, next checkpoint, don't fall.
- **First:** one **Player Spawner** per player, six platforms, one **Player Checkpoint**, one trap (a **Prop Mover** with **Player Damage On Collision** 200), a **Trigger** at the goal that activates **End Game**, and below everything a **Damage Volume** on **Elimination**.
- **Numbers:** **Respawn Time** from 5 seconds down to 1 or less. A checkpoint after every 3 to 5 jumps. One new idea per level: first safe, then fast, then mixed.
- **Verse for:** platforms that vanish, a time for each player, the best level saved.
- **Goes wrong:** two **Prop Movers** on one prop: only the one started last works, and it either moves or turns. For both: `Prop.MoveTo(Where, 2.0)` in Verse, with a `transform`.

## Tycoon
- **Loop:** a machine earns, the money buys the next one.
- **First:** one machine that pays, one button that buys the second.
- **Devices:** **Item Granter** with gold, **Conditional Button** that takes it (**Consume Key Items** on), a **Barrier** that goes, or a **Prop Manipulator** with **Start Hidden** that shows the machine. **Show Gold Resource Count** in Island Settings.
- **Numbers:** first purchase after 15 seconds, second after 40. Each price 1.6 times the one before, each income 1.4 times.
- **Verse early:** price and income of all machines in one array, money in a map per player, one loop that pays each second.
- **Goes wrong:** the plot of somebody who left stays taken. Free it in `PlayerRemovedEvent`. Hundreds of things on a belt make it slow: count numbers.

## Zone wars and box fights
- **Loop:** build, fight, one is left, again.
- **Box, as Epic builds it:** 3 by 5 tiles and 2 high. Two **Barriers** as **Hollow Box** around the players, one opaque **Box** in the middle, a **Timer** whose **On Success** disables all three. A **Class Designer** gives the weapons, shields and 500 wood. Island Settings: 2 players, **Default Class Identifier** 1, **Spawn Limit** 1, an odd number of rounds.
- **Zone:** **Advanced Storm Controller** with **Use Custom Storm Phases** and one beacon per phase. Three minutes, five phases.
- **Numbers:** 10 seconds to build, a round of 60 to 90.
- **Verse for:** scores over rounds, sides and weapons that change.
- **Goes wrong:** one side has the better ground: swap sides.

## Prop hunt
- **Loop:** hide, hold still, run.
- **First:** one room with 30 things, one hunter, 15 seconds head start.
- **Devices:** **Class Designer** hands out the Prop-O-Matic. One **Prop-O-Matic Manager** (more aren't allowed) shows all hidden players every 15 seconds.
- **Numbers:** three minutes, one hunter for four props. Each thing at least five times, or the copy is obvious.
- **Verse for:** teams, points for each second alive, caught props that become hunters.
- **Goes wrong:** everybody hides as the smallest thing. Keep tiny things out, and leave **Prop Health Behavior** on **Scale With Size**.

## Horror and escape room
- **Loop:** look, find, combine, the door opens.
- **First:** one room, one key, one door, one sound.
- **Devices:** **Conditional Button** with the key, **Lock** on a door, **Perception Trigger** for when somebody looks, **Audio Player**, **Post Process**.
- **Numbers:** three rooms, 20 minutes. First scare after two minutes, a hint after 90 idle seconds.
- **Verse for:** codes, switches in the right order, a key for the whole group.
- **Goes wrong:** the player with the key leaves. Keep the key in Verse, not in a pocket. Epic allows scary, not intense or for long.

## Waves of enemies
- **Loop:** hold out, earn, improve, a bigger wave.
- **First:** one **Creature Spawner**, one weapon, one gate.
- **Devices:** **Creature Manager** for health and damage of a kind, **Guard Spawner** for armed ones, **Vending Machine** (three items, for gold).
- **Numbers:** ten waves, the first with five enemies, each 1.25 times the one before, 10 seconds between. At most 30 at once.
- **Verse for:** counting `EliminatedEvent` and starting the next wave.
- **Goes wrong:** nothing spawns, because nobody is within **Activation Range** (7 tiles). Or the wave never ends: without **Limit Spawned Creatures** the spawner refills. Its **Total Spawn Limit** counts once, so each wave gets its own spawner. **Despawn Type** on **Do Not Despawn**, or creatures vanish uncounted.

## Racing
- **Loop:** drive, corner well, beat your time.
- **First:** a ring with four corners, two cars, one **Race Manager**, eight numbered **Race Checkpoints**.
- **Devices:** a **Pickup Truck Spawner** first, the **Vehicle Spawner** for fast cars that drive on walls. A hollow **Barrier** holds each car until the start.
- **Numbers:** a lap of 40 to 60 seconds, three laps, the road three cars wide.
- **Verse for:** best times that stay, places during the race.
- **Goes wrong:** somebody walks the lap. **Allow Players to Pass without Vehicle** on **No**.

## Hub and roleplay
- **Loop:** take a role, do its job, meet others.
- **First:** one street, three roles, one job each.
- **Devices:** **Class Selector UI** with one **Class Designer** per role (**Visible In UI** on), **Item Granter** for the pay, **Matchmaking Portal** to other islands.
- **Numbers:** 12 people fill one street and vanish in a city.
- **Verse for:** jobs, pay, what a player owns.
- **Goes wrong:** latecomers only watch. **Join in Progress** on **Spawn**.
