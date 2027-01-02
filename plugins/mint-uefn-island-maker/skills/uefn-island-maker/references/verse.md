# Verse: what goes wrong most often

Checked with UEFN 44.10. Four spaces per level, no tabs. `==`, `!=`, `&&`, `||`, `!` and `//` are syntax errors. There is no null, `continue`, lambda or function inside a function.

## What can fail
- **Square brackets can fail, round ones can't.** `if (Character := Agent.GetFortCharacter[]) { Character.Hide() }`. The same with `Players[0]`, `Coins[Agent]`, the cast `player[Agent]` and `Character.TeleportTo[Where, Facing]`. With a fallback you need no `if`: `Old := Coins[Agent] or 0`.
- **Comparing:** `=` is equal, `<>` is not equal, and both can fail: `if (Score >= 10, not IsOut?) { ... }`.
- **Own function that may fail:** `CanPay(Agent:agent, Price:int)<transacts><decides>:void = Coins[Agent] >= Price`, called as `CanPay[Agent, 50]`. Never together with `<suspends>`, and no early `return` in it.
- **Check in the brackets, act in the body.** What the brackets of an `if` change is undone when it fails. A device call such as `Granter.GrantItem(Agent)` can't be undone, so there it gives the `no_rollback` error.

## Variables
- `var Wave:int = 0`, later `set Wave += 1`. Not `var Wave := 0`. Reuse no name that is already in view. A field or local called `Round`, `Last` or `Max` clashes with Verse's own.
- A variable on the device is everybody's. Per player: `var Coins:[agent]int = map{}`. Fill it in `OnBegin` for those who are there and in `PlayerAddedEvent` for those who come later. `GetParticipants()` also has test players and AI characters, `GetPlayers()` doesn't.
- Writing into a map or array can fail: `if (set Coins[Agent] = Old + 5) {}`. With a new key `+=` fails. What stands right of the `=` in a `set` must not fail: get `Players[0]` in an `if` first.
- Whole and decimal numbers don't mix: `Count * 1.0`, back with `Round[X]`. Divide whole numbers with `Quotient[Count, 3]`.
- Option: `var Winner:?agent = false`, `set Winner = option{Agent}`, `if (Who := Winner?) { ... }`.
- `set Queue += array{Agent}` appends. A map can't delete a key: build a new one without it.
- A field's default can't call a function. Set it in `OnBegin`.

## Time
- Only a `<suspends>` function can wait. `OnBegin<override>()<suspends>:void =` can, an event handler can't, so it starts one: `OnPress(Agent:agent):void = spawn{OpenLater(Agent)}`. `spawn{ }` holds exactly one call.
- `race:` goes on with the first of its lines and stops the others. For a time limit put `RoundOver.Await()` and `Sleep(90.0)` on two lines below it.
- An endless `loop:` without `Sleep(0.0)` or `Await()` is a runtime error, and that stops all Verse on the island.
- `break` leaves a `loop:`, never a `for`. Filter in the head: `for (P : Players, Score := Scores[P], Score >= 10) { ... }`.

## Events
- `Button.InteractedWithEvent.Subscribe(OnPress)`, without brackets after `OnPress`. Some events are functions: `GetPlayspace().PlayerAddedEvent().Subscribe(OnJoin)`, `Character.EliminatedEvent().Subscribe(OnOut)`.
- The handler takes what arrives: `(Agent:agent)` from a button, `(MaybeAgent:?agent)` from a trigger or timer, `(P:player)` from `PlayerAddedEvent`, `(Result:device_ai_interaction_result)` from a creature or guard spawner's `EliminatedEvent`, `(Result:elimination_result)` from a character's.
- Own event: `RoundOver:event(agent) = event(agent){}`, then `RoundOver.Signal(Agent)`. `Subscribe` works on it since 43.00. A signal that comes before somebody waits is lost.
- One handler for ten buttons doesn't know which was pressed. Make a class `presser` with `Index:int` and its own `OnPress`, then `Button.InteractedWithEvent.Subscribe(presser{Index := I}.OnPress)`.

## Devices and text
- `@editable`, and on the next line `Button:button_device = button_device{}`. The default is an empty stand-in: pick the real one in **Details**. For many, in order: `Doors:[]barrier_device = array{}`.
- Fields that belong together, such as a machine's button, price and income: `machine := class<concrete>:`, each field with its own `@editable` and a default, then `Machines:[]machine = array{}`, also `@editable`.
- A hundred coins: `coin_tag := class(tag){}` (from `/Verse.org/Simulation/Tags`), **Verse Tag Markup** on each, then `for (Obj : Self.FindCreativeObjectsWithTag(coin_tag), Coin := trigger_device[Obj]) { ... }`.
- Players read a `message`, not a `string`: `Hello<localizes>(Who:agent):message = "Hi, {Who}"`, at file or class level, only parameters in the braces. An `agent` shows as the name. `Hud.Show(Agent, Hello(Agent), ?DisplayTime := 3.0)` is for one player, without the first `Agent` for all.

## Saving
- `player_save := class<final><persistable>:` with fields that have a default and no `var`. At file level: `var Saves:weak_map(player, player_save) = map{}`. It has no length and no `for`. Only such a map of `player` or `session` may be a `var` there.
- Somebody new has no entry. Make one only then, or you wipe what is saved: `if (not Saves[P], set Saves[P] = player_save{}) {}`.
- To change one field, write a whole new value and copy the rest: `if (Old := Saves[P], set Saves[P] = player_save{Coins := Old.Coins + 5, Level := Old.Level}) {}`.
- Once a player has left, it is too late. Save with every purchase and every 30 seconds.
- After publishing you can only add fields with a default, and only to a class, not to a struct. Renamed, removed or retyped ones don't compile.
- 256 KB per player and map: test with `FitsInPlayerMap[NewSave]`. One map is enough, 6 are allowed since 43.00.

## Positions
`/Verse.org/SpatialMath`: `vector3{Forward := 100.0, Left := 0.0, Up := 50.0}`, in cm. Old code with `X, Y, Z` uses `/UnrealEngine.com/Temporary/SpatialMath`, which gives warnings from 45.00 on. Left is minus Y. Import only one per file.

## In the Book of Verse, not released
`live`, `await`, `upon`, `when`, `batch`, `NextTick()`, `Cancel()` on a task, sticky events, unions, `set M[K] : false`. Released in 44.10: `<predicts>` runs a function at once on the player's device, for sights and sounds, never for money or damage.
