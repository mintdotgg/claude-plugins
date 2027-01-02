# Blueprint graphs, written out

An arrow is the white wire, a bracket holds the pins that change, `self` is the Blueprint you are in.

## Before you get stuck

- **The right Blueprint:** keys and casts belong to the character you really play, the **Default Pawn Class** of the level's GameMode.
- **Order:** components, variables, **Compile**, then default values.
- **Event of a component:** right-click it under **Components**, **Add Event, Add OnComponentBeginOverlap**.
- **Every other node:** pull a wire from a pin into the empty graph and type the name. Then **Target** is right. After a right-click it is `self`.
- **A new key:** Content Browser, right-click, **Input, Input Action**, name `IA_Use`. Open the mapping context of your level (`IMC_Default`, in Combat `IMC_Combat`): **Mappings** (since 5.7 under **Default Key Mappings**), **+**, choose it, click the keyboard, press E. In the character's graph right-click, type `IA_Use`, take it from **Enhanced Action Events**. **Started** fires once, **Triggered** in every frame while the key is down, **Completed** on release. The arrow at the bottom of the node shows them all.
- **A cast** that fails says nothing. While testing, put a `Print String` behind **Cast Failed**.

## Door that swings: `BP_Door`, parent Actor

Components under `DefaultSceneRoot`: `Hinge` (Scene), in it `Leaf` (Static Mesh, moved sideways by half its width). Beside it, not inside: `Box` (Box Collision, preset **Trigger**). On `Leaf` turn **Generate Overlap Events** off, or the door sets off its own box.

1. Right-click, **Add Timeline**, not **Add Timeline Component**. Name `Swing`. Double-click it: **Length** 0.5, **Track, Add Float Track** `Alpha`, right-click the curve for two keys: time 0 value 0, time 0.5 value 1.
2. `On Component Begin Overlap (Box)` → `Swing` at **Play**
3. `On Component End Overlap (Box)` → `Swing` at **Reverse**
4. `Swing`, pin **Update** → `Set Relative Rotation` (Target = Hinge, New Rotation = `Make Rotator` with Z (Yaw) = Alpha × 90)

With a key: a Boolean `Has Key` in the character, and between step 2 and the Timeline a cast to it (Object = Other Actor) and a `Branch`.

## Use what you look at

An interface `BPI_Use` (Content Browser, right-click, **Blueprint, Blueprint Interface**) with a function `Use` and one input `User` (Actor). In the character:

1. `IA_Use`, pin **Started** → `Line Trace By Channel` (Start = `Get World Location` of the camera, End = Start + `Get Forward Vector` of the camera × 250, Trace Channel = Visibility). In third person add the length of the camera arm. **Draw Debug Type** on **For Duration** shows the line.
2. → `Branch` (Condition = Return Value)
3. **True** → `Use (Message)` (Target = Hit Actor from `Break Hit Result`, User = self)

In the door: **Class Settings, Implemented Interfaces, Add**, then `Event Use` → `Flip Flop`, **A** → `Swing` at **Play**, **B** → **Reverse**. Without the interface nothing happens, and no error comes.

## Health

`Health` (Float, 100) in everything that can be hit.

1. `Event AnyDamage` → `Set Health` (Health = Get Health - Damage) → `Branch` (Condition = Health <= 0)
2. **True** for an enemy → `Destroy Actor`. For the player → `Get Current Level Name` → `Open Level (by Name)` (Level Name = Return Value)

Who hits: `Apply Damage` (Damaged Actor = the target, Base Damage = 25, Damage Causer = self).

## Enemy that comes: `BP_Enemy`, parent Character

`Mesh` needs a **Skeletal Mesh Asset**, or nobody sees it. **Class Defaults, Pawn, Auto Possess AI: Placed in World or Spawned**. In the level a **Nav Mesh Bounds Volume** around the floor.

1. `Event BeginPlay` → `Chase` (Custom Event)
2. `Chase` → `AI MoveTo` (Pawn = self, Target Actor = `Get Player Character`, Acceptance Radius = 100)
3. **On Success** → `Apply Damage` (Damaged Actor = `Get Player Character`, Base Damage = 10) → `Delay` 1.0 → `Chase`
4. **On Fail** → `Delay` 0.2 → `Chase`

## Waves: `BP_Waves`, parent Actor

Variables `Left` (Integer, 5) and `WaveClock` (Timer Handle).

1. `Event BeginPlay` → `Set Timer by Event` (Event = the red square of `SpawnOne`, Time = 1.5, **Looping** on) → `Set WaveClock` (Return Value)
2. `SpawnOne` (Custom Event) → `Spawn Actor from Class` (Class = BP_Enemy, Spawn Transform = `Get Actor Transform`, Collision Handling Override = Try To Adjust Location, But Always Spawn) → `Set Left` (Get Left - 1) → `Branch` (Left <= 0)
3. **True** → `Clear and Invalidate Timer by Handle` (Handle = WaveClock)

## Score and pause, in the PlayerController

`WBP_Score` and `WBP_Pause`: right-click, **User Interface, Widget Blueprint**, **User Widget**. A new one is empty: first a **Canvas Panel**. A text that changes needs **Is Variable**.

1. `Event BeginPlay` → `Create Widget` (Class = WBP_Score) → `Set ScoreWidget` → `Add to Viewport`. New score: `SetText (Text)` (Target = the text in ScoreWidget).
2. `IA_Pause` (key P: in the editor Esc ends Play), pin **Started** → `Branch` (Condition = `Is Game Paused`). Check **Trigger When Paused** in `IA_Pause`, or the key can't end the pause.
3. **False** → `Create Widget` (Class = WBP_Pause) → `Set Menu` → `Add to Viewport` → `Set Game Paused` (on) → `Set Input Mode Game And UI` (Player Controller = self) → `Set Show Mouse Cursor` (on)
4. **True** → `Remove from Parent` (Target = Menu) → `Set Game Paused` (off) → `Set Input Mode Game Only` (Player Controller = self) → `Set Show Mouse Cursor` (off)

## Saving: `BP_Save`, parent SaveGame

Only variables. Keep it in your own GameInstance (**Project Settings, Maps & Modes, Game Instance Class**).

1. `Event Init` → `Does Save Game Exist` (Slot Name = Main, User Index = 0) → `Branch`
2. **True** → `Load Game from Slot` (the same two) → `Cast To BP_Save` → `Set Save`
3. **False** → `Create Save Game Object` (Save Game Class = BP_Save) → `Set Save`
4. To save: change the values in `Save`, then `Save Game to Slot` (Save Game Object = Save, the same two)

Save names, numbers and places, not things in the level.
