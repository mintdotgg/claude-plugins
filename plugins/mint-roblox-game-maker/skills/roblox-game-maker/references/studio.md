# Studio: where things go

## Where each thing lives

| What | Where | Kind |
| --- | --- | --- |
| Rules, money, prizes, rounds, saving | ServerScriptService | Script |
| Camera, keys, effects, sounds for one player | StarterPlayer, StarterPlayerScripts | LocalScript |
| Buttons and displays | StarterGui, in a ScreenGui | LocalScript |
| Tables and functions that several scripts need | ReplicatedStorage (both sides) or ServerScriptService (only the server) | ModuleScript |
| RemoteEvents, effects that players see | ReplicatedStorage | |
| What is put into the world later: maps, pets, tools | ServerStorage | |
| Tools everybody starts with | StarterPack | Tool |

A LocalScript in the Workspace does nothing. A Script in ServerStorage does nothing either, until it is put into the world.

## What the server decides

A player's computer can be changed, so it only asks. A RemoteEvent carries the wish: "I want to buy the sword." The server looks up the price in its own table, looks whether the money is there and whether the player stands near the shop, takes the money and gives the sword. Never let the player's side send a price, an amount of money or "I hit him for 50 damage". Check every value that arrives: is it the right type, is it in the table, was the last wish at least a moment ago?

## Money on the leaderboard

When a player joins, the server puts a Folder with the exact name `leaderstats` into the player, and an IntValue for each number into it. If the name is spelled differently, nothing shows up. Only the server changes the values.

## Saving

1. Publish the place once with **File, Publish**. Then **File, Experience Settings, Security, Enable Studio Access to API Services**, and **Save**, or saving fails in Studio. Studio then uses the same data as real players, so once the game is live, test saving in a separate copy.
2. Load when the player joins, save when the player leaves, every two minutes in between, and for everybody when the server closes (`BindToClose`). That last step has only 30 seconds, so save all players at the same time, not one after another.
3. Every call can fail: put it into `pcall`, try it three times with a pause.
4. If loading failed, don't save for this player. Otherwise a fresh zero overwrites everything they had. This is the worst fault of all, and the most common one.
5. Save one table for each player, not ten single numbers, and use `UpdateAsync`.

## Things that exist many times

Give all coins the same tag in the **Tags** section at the bottom of **Properties**, and let one Script find them with `CollectionService` and connect every one. Something that is touched fires many times a second: note who touched it and wait half a second before it counts again. `Touched` gives a part of the body; the player comes from `Players:GetPlayerFromCharacter` with its parent.

## Free models into the place

1. **File, Save to Roblox** first. **File, Import**, choose the `.glb` files, **Import**. They go into the user's own account.
2. Roblox counts in studs, 0.28 m each. In the import window set **Scale Unit** to **Meter**; it stands on studs at first. A house of 6 m is then 21 studs high. Correct small differences with the model's **Scale**, never by pulling at one side.
3. Everything that does not move: **Anchored** on. Small decoration: **CanCollide** off.
4. Collision of a mesh: **Box** for crates, **Hull** for solid shapes without openings, **Default** when a shape has hollows, **PreciseConvexDecomposition** for what one walks into. For trees, turn **CanCollide** off and put an invisible, anchored pillar in the middle.
5. A model that stands a hundred times costs hardly more than once, as long as you import it once and duplicate it in Studio with the same texture. Importing the file again makes a new mesh.

## Phones

Most players are on phones. Buttons at least as big as a thumb, nothing in the lower left and right corners (the stick and the jump button are there), text large. Choose a phone in **Device Simulator** above the 3D view, or in **Device Emulator** under **Test** if your Studio doesn't have it yet. Everything that needs a key needs a button or a ProximityPrompt.

## Selling something, later

Game passes for what a player owns for good, developer products for what is used up. The server gives what was paid for. Developer products go through one `ProcessReceipt` function, which confirms a purchase only once it is saved. Game passes don't go through it: check `UserOwnsGamePassAsync` when the player joins, and `PromptGamePassPurchaseFinished` right after a purchase. First the game has to be worth coming back to.
