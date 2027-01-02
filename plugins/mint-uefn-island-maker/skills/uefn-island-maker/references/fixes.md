# When something does not work

Ask for the first red line: in the **Message Log** after **Build Verse Code**, or in the running game under Esc, **Island Settings**, **Log**. The first one counts, the others often come from it. If nothing is red, put `Print("here")` into the first line of `OnBegin`. Does it appear?

| What they see | Why | What to change |
| --- | --- | --- |
| "Expected block, got ..." or "Unexpected ... following expression" (3100) | A line in another language: `module X` at the top, `let`, `const`, `as int`, `if` without brackets. Or the indentation got lost in pasting | Write that line in Verse. Four spaces per level, no tabs. Paste the whole file, not a piece |
| "... 'decides' effect, which is not allowed by its context" (3512) | A call that can fail stands outside an `if` | `if (X := Call[]) { ... }`, or `Call[] or Default` |
| The same with 'no_rollback' | A device call, or an own function without `<transacts>`, stands in the brackets of an `if` or in a `<decides>` function | Device calls into the body, `<transacts>` on own functions |
| The same with 'suspends' | `Sleep`, `Await` or `MoveTo` in a function that can't wait | An own `<suspends>` function, started with `spawn{ }` |
| "... expects a value of type ..., but this argument is an incompatible value" (3509) | `?agent` or `agent` where an `agent` or `player` is wanted, `int` and `float` mixed, old and new `vector3` | `if (A := MaybeAgent?)`, `if (P := player[Agent])`, `Count * 1.0`, one SpatialMath per file |
| "Unknown identifier" (3506) | A `using` line is missing, a typo, or this version has no such name | Look it up in the digest. Often missing: `/Fortnite.com/Characters`, `/Verse.org/Simulation`, `/Verse.org/Simulation/Tags`, `/Verse.org/Random` |
| "Ambiguous identifier" (3588), often after an update | A field or local has the name of something built in, such as `Round` or, new in 43.00, `Last`. Or a folder in the project has the name of a new module of Epic, `UI` or `Map`. Or both SpatialMath modules are imported | Rename it, or write the full path before the name. Keep one import |
| The own device isn't in the Content Browser, a new field isn't in **Details** | New things appear only when all Verse files compile. Or the field has no `@editable` | Repair the first red line, build again |
| Saving is blocked, "placeholder" | A device in the level has lost its class: renamed, deleted, or the Verse doesn't compile | Repair the code or give the old name back. For a new name **Tools, Data Recovery, Replace** |
| Nothing happens, nothing red | The Verse device isn't in the level, its field in **Details** is empty, or the game hasn't started | Drag it in, pick the devices, **Start Game** |
| The island still does the old thing | The change wasn't pushed | **Push Changes**, until the yellow cloud in the **Edit List** is gone |
| All Verse stops in the middle of the game | A runtime error, mostly an endless `loop:` or a `spawn` inside one | The log names it. For a live island: Content Service portal, tab Verse, 30 days back |
| It works once | `Await()` waits once, or **Times Can Trigger** is 1 | `Subscribe`, or a `loop:` around it. Set it to infinite |
| Works alone, not with two, or the second one falls from the sky | One variable for everybody, or `Players[0]`. A **Player Spawner** holds one player | A map per player, a spawner per player. Try it with **Test Players on Start** and `GetParticipants()` |
| Somebody who joins later has nothing, or only watches | `OnBegin` ran before, and **Join in Progress** isn't on **Spawn** | `PlayerAddedEvent()` and that setting |
| An elimination brings nobody points | The result holds options | In an `if`: `Who := Result.Source?` at a creature or guard spawner, `Who := Result.EliminatingCharacter?.GetAgent[]` at a character |
| Progress is gone at the next test | Every new edit session begins empty. Or the code gives everybody a fresh save | Test within one session. Write a fresh save only when `not Saves[P]`. Once the island is live: **Persistence Behavior: Edit Session** on **Import From Live** |
| "... not compatible with the type of the published definition" (V3645) | A saved field was renamed, removed or retyped | Put it back. Only add fields with a default |
| Health, weapons or items aren't what was set | A **Class Designer** or **Team Settings and Inventory** wins over Island Settings. Or nobody has the class | Change it there. Give **Class Identifier** and, in Island Settings, **Default Class Identifier** the same number |
| A published island finds no game | **Minimum Players** stands at 8 | As low as the game allows, 1 or 2 |
| People walk through a model, or get stuck in the air beside it | No collision, or one big box around it | Collision in `uefn.md` |
| An imported model is in pieces, 100 times too small, or stiff | Its parts weren't combined, an OBJ or FBX in meters, or it came in without its movement | Import again: **Combine Static Meshes**, a uniform scale of 100, **Skeletal Mesh** with animations. Last way: open it in Blender, export it as FBX |
| The session doesn't launch, "validation" | A mesh, texture or setting that UEFN doesn't allow | Right-click the asset: **Conform Static Mesh**, **Conform Texture**, or **Asset Actions, Fix Validation Issues** |
| It can't be published | Over 300 MiB, something Experimental is switched on, or the account isn't in the Developer Program | **Map Memory Budget**, **Project Settings**, Publishing in `uefn.md` |

If the same fault comes back, look for its cause one step earlier instead of putting a second patch on top.
