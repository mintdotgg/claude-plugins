# When something does not work

Ask for the red line in **Output** first (**Window, Output**). It names the script and the line. Without one, ask what they did, what they expected and what happened.

| What they see | Why | What to change |
| --- | --- | --- |
| Nothing happens, nothing red | The script is of the wrong kind or lies where it does not run | The table in `studio.md`. Put a `print` in its first line: does it appear? |
| "attempt to index nil with ..." | Something was not there yet, or has another name | Names exactly as in the Explorer, capital letters too. On the player's side `WaitForChild` |
| "Infinite yield possible on ..." | It waits for something that never comes | The name is wrong, or it lies in a place that the player's side cannot see (ServerStorage) |
| Works in Studio alone, not with two | A LocalScript changed the world, and only for this player | Let the server do it. Try it with two players: choose **Server & Clients** in the dropdown beside **Play** at the top left, set two clients, press **Play** |
| The coin counts five times | `Touched` fires for every body part | Note it, wait half a second, or remove the coin first and then pay |
| Money is zero after coming back | Not saved, or saved after loading had failed | The five points under Saving in `studio.md` |
| "Studio access to APIs is not allowed" | The switch is off, or the place is not published | **File, Experience Settings, Security**. Publish the place first |
| The leaderboard shows nothing | The folder is not called `leaderstats`, or does not lie in the player | Exactly that name, in small letters |
| The button works once | The connection was made inside another one, or the GUI was created again at respawn | Connect once, outside. Or **ResetOnSpawn** off |
| The player falls through the floor | The floor is not anchored, or **CanCollide** is off | Both on. For a mesh look at **CollisionFidelity** |
| A platform moves but the player slides off | Its place is set directly | Move it with AlignPosition or PrismaticConstraint |
| A tween plays, but it jerks | It runs on the server | Let every player's side play it, the server only says when |
| The model is huge, tiny or lies down | **Scale Unit** was not set to meters | Import again with **Scale Unit** on **Meter**, or set the height with **Scale**: meters times 3.57. If it lies down, change **World Up** in the import window |
| The model is grey | Its colors were lost when importing | Set the color of each part by hand, or import the `.glb` again and read the warnings in the import window |
| It gets slower and slower | Things are made and never removed, or a loop without a pause | `Debris` or `Destroy`; every `while` loop needs a `task.wait` |
| It jerks for everybody | Too many parts that move, too many unanchored ones | Anchor what stands. **Window, Performance, Stats**, and the MicroProfiler if that is not enough |
| Nobody stays longer than a minute | The start is unclear | Something to do and something won within 30 seconds, without reading |

After the repair say how they can see that it is right again. If the same fault comes a second time, look for its cause one step earlier, don't put a second patch on top.
