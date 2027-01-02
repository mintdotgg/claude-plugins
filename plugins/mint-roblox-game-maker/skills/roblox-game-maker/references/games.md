# Nine kinds of games

Each with its loop, its parts, its numbers and what comes first. Lengths in studs; a player is about 5 high, walks 16 a second, jumps about 7 high. A jump at walking speed carries about 9 forward from takeoff to landing. Numbers are a start: change them while playing.

## Obby (obstacle course)
- **Loop:** jump, reach the next checkpoint, don't fall.
- **First:** six platforms, one checkpoint, one part that kills. Half an hour.
- **Numbers:** gaps of 4 to 6 are easy, 7 to 8 need care. Keep gaps that everybody must cross to 8 or less. A longer run-up doesn't help, because a player always walks at 16. For wider gaps add a speed pad or a jump pad, and try every one yourself. Platforms 6 wide at the start, 3 later. A checkpoint after every three to five jumps. Ten stages are a game, thirty a good one.
- **Parts:** checkpoints that remember the stage; parts that kill, vanish, turn or push; a skip for a hard stage; a clock.
- **Each stage has one new idea:** first safe, then fast, then together with the one before. After a hard one an easy one.
- **Goes wrong:** the player comes back at the start, because nobody noted the stage at respawn. Turning platforms don't carry the player: move them with a constraint, not by setting their place.

## Tycoon
- **Loop:** machines drop things, the belt sells them, the money buys the next machine.
- **First:** one dropper, one belt, one collector, one button that buys a second dropper.
- **Numbers:** the first purchase after 15 seconds, the second after 40, then each price about 1.6 times the one before while income grows 1.4 times. The end of the first floor after 15 to 20 minutes.
- **Parts:** plots that somebody claims; buttons that show what comes next; everything that is bought lies ready in ServerStorage and is put into the plot.
- **Goes wrong:** hundreds of dropped parts make it slow. Remove each at the collector and after 20 seconds, and never have more than 60 on a plot.

## Simulator
- **Loop:** click or swing, fill the bag, sell, buy a better tool, reach the next area.
- **First:** one thing to hit, one bag, one place to sell, two tools.
- **Numbers:** the bag is full after 20 to 30 seconds; the second tool after two minutes; a new area after ten minutes. Each area gives about five times more and costs about eight times more.
- **Parts:** tools, areas behind gates, pets that follow and multiply, a rebirth that begins again with a bonus.
- **Goes wrong:** the click is counted on the player's computer and can be faked. The server counts, and not more often than the tool allows.

## Tower defense
- **Loop:** place towers, a wave comes, earn, improve.
- **First:** one path of ten invisible points, one enemy that walks along them, one tower that hits the nearest.
- **Numbers:** 20 waves; the first with five slow enemies; health times 1.25 for each wave; a pause of 10 seconds. A tower pays for itself in about 12 enemies.
- **Parts:** towers with range, damage, fire rate and price in one table; upgrades; three kinds of enemies: many, fast, strong.
- **Goes wrong:** enemies that are full characters make it slow. Simple models that the server moves along the points are enough, and the screen of each player shows them smoothly.

## Horror
- **Loop:** look for something in the dark while something looks for you.
- **First:** one corridor with three rooms, a flashlight, a key, a door, a sound.
- **Numbers:** ten minutes. The first fright not before the second minute. Two quiet minutes between two loud ones. Visible for 20 to 30 studs through fog.
- **Parts:** light and sound do most of it. The thing that follows is heard before it is seen, and it is slower than somebody who runs, but it never stops.
- **Goes wrong:** too dark to play on a phone in daylight. Try it there.

## Racing
- **Loop:** drive, take the corner well, beat your own time.
- **First:** a ring with four corners, one car, a start, a time.
- **Numbers:** a lap of 40 to 60 seconds; the road three cars wide; eight checkpoints that have to be passed in order, so that nobody takes a short cut.
- **Parts:** cars, a start with a countdown, the best time on a board, later the ghost of the best lap.
- **Goes wrong:** cars tip over. Make the lower part heavy and the upper part light, and give the car a button that sets it upright.

## Pets and collecting
- **Loop:** earn, open an egg, a new pet follows you and makes you earn faster.
- **First:** one egg, five pets, one that follows.
- **Numbers:** chances that add up to 100 and are shown at the egg: 50, 30, 15, 4, 1. Three pets at once at the beginning. If the egg costs Robux, or coins that Robux can buy, read the rule about random prizes under Be honest in `SKILL.md` first.
- **Goes wrong:** pets that push the player around. They don't collide with anything.

## Roleplay and town
- **Loop:** take a role, do its little task, meet others.
- **First:** one street with four houses, three roles that one chooses at a board, one task for each.
- **Parts:** houses to claim, cars, clothes, doors, something to do in every building. An empty building is worse than none.
- **Goes wrong:** the map is too big for the number of players. Twelve people in one street is life, in a city it is emptiness.

## Rounds with others
- **Loop:** wait, a map comes, play for three minutes, a winner, again.
- **First:** a lobby, one map, one rule ("the floor falls away"), a winner.
- **Numbers:** a round of two to three minutes, 15 seconds in between, from two players on. Most players who are out wait no longer than a minute, or have something to do in the lobby.
- **Parts:** one script on the server that leads through lobby, map, game and end and tells everybody what is happening now.
- **Goes wrong:** somebody leaves in the middle and the round never ends. Count who is still there every second.
