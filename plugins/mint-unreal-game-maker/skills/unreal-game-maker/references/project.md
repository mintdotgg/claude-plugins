# A project today

## Version

- **5.9:** for C++ Visual Studio 2022 from 17.14, or 2026 with the MSVC toolset 14.50; Unreal refuses 14.51. On a Mac Xcode 26.1.1, not 26.4. Games for the browser are experimental: the project needs a C++ class, and Nanite is missing.
- **5.8:** quality **Medium** keeps a cheap version of Lumen. Before that it had none.
- **5.7:** new projects use Substrate. A new material still shows **Base Color** and **Roughness**.
- **5.6:** template variants and a new toolbar over the viewport. Older videos show other menus.
- To a newer version only with **Open a Copy**: there is no way back.
- **A new project:** **Scalable** instead of **Maximum** for a phone or a weak computer. C++ can come later: **Tools, New C++ Class**.

## Who holds what

- **GameMode:** the rules, on the server only. **GameState:** score and time for all. **PlayerController:** keys, cursor, menus; it stays when the character dies. **GameInstance:** survives a change of level.
- **GameMode Override** in **Window, World Settings** wins over **Project Settings, Maps & Modes, Default GameMode**. In a new level of your own, set it to the GameMode from `Content/Variant_...`, or flashlight, weapons and laps are missing. Its **Default Pawn Class** is the player.

## Input

- One **Input Action** for each thing the player can do, one **Input Mapping Context** with the keys. In the templates since 5.6 the PlayerController adds that context to the player, not the Character. In your own project the shortest way is **Project Settings, Enhanced Input, Default Mapping Contexts**.
- WASD in one 2D action: W **Swizzle Input Axis Values**, A **Negate**, S both, D nothing.

## C++

- Rules in a base class, mesh and sound in its Blueprint child, effects as `BlueprintImplementableEvent`. No asset paths in C++: they break when a file moves.
- New module, new entry in `PublicDependencyModuleNames` of the `Build.cs`: `EnhancedInput`, `UMG`, `AIModule`.
- After a change in a header: close the editor, build **Development Editor**, open it again. **Live Coding** (**Ctrl Alt F11**) is for changes inside functions.
- In their project, compile before you hand it over, editor closed: build script in `Engine/Build/BatchFiles`, target = project name + `Editor`, `Development`. Close it for `.ini` files, too: they are read at the start.

## Python in the editor

For jobs that repeat 50 times. Put the script into `Content/Python`, then **Tools, Execute Python Script**. `unreal.get_editor_subsystem(unreal.EditorActorSubsystem)` places things, the same with `unreal.EditorAssetSubsystem` loads and saves, `with unreal.ScopedEditorTransaction("Trees"):` makes it one Undo. Most of `EditorLevelLibrary` is out of date. From 5.8 on `BlueprintGraphEditor` builds graphs, experimental: try one node first. Don't guess names: with **Editor Preferences, Plugins, Python, Developer Mode** on, Unreal writes the API of this version to `Intermediate/PythonStub`.

## Collision

Block against Overlap gives Overlap: the weaker answer counts. Solid things **BlockAll**, zones **Trigger**, falling things **PhysicsActor**, what you only see **NoCollision**.

## Free models

1. In one piece: drag the `.glb` into a folder of the Content Browser. In the dialog **Combine Static Meshes** on **Combine All**, **Build Nanite** off only for glass. Missing there? Turn off **Show Only Essential Properties**.
2. With parts that move (wheels, lids): **File, Import Into Level**. Each part becomes an actor that turns around its axle or hinge. Set **Mobility** to **Movable** first: it comes in as **Static**.
3. Double-click the mesh: the last number of **Approx Size** is the height from `models.md` × 100.
4. **Collision.** The importer puts one rough box around the whole model; **Show, Simple Collision** shows it. Fine for a barrel. Table or car: menu **Collision, Auto Convex Collision**. House, gate or shelf that stands still: **Details, Collision Complexity, Use Complex Collision As Simple**. That one can't fall or be pushed.
5. Models look along +Y, Unreal's forward is +X. In a Character: mesh **Rotation** Z -90, or it runs sideways, **Location** Z minus **Capsule Half Height**. One clip: **Animation Mode, Use Animation Asset**, or the node `Play Animation`.

## Light and speed

- No sun or sky: **Window, Env. Light Mixer**. Keep lights **Movable**: Lumen ignores static ones.
- `stat unit` in the console: the largest of Game, Draw and GPU is the brake. Game: too much in Tick, too many Characters. Draw: too many objects. GPU: `stat gpu` names the pass.
- Slow editor: **Performance and Scalability, Viewport Scalability** to Medium. The game has its own setting: `Get Game User Settings` → `Set Overall Scalability Level` (0 Low to 4 Cinematic) → `Apply Settings`. Epic aims **High** at 60 frames on a console, **Medium** at 60 on a middling PC; **Low** has no Lumen.
- **Lumen** wants an RTX 2000, RX 6000, Arc A or newer, Nanite on a Mac an M2. For older machines decide early, or you light everything twice: **Project Settings, Rendering**, **Dynamic Global Illumination Method** None, **Reflection Method** Screen Space, **Shadow Map Method** Shadow Maps.

## Packaging

1. **Project Settings, Maps & Modes, Game Default Map**. Empty means a black screen.
2. **Platforms, Windows**: **Build Configuration** Development, at the end **Shipping**, then **Package Project**. A Blueprint project needs no other software for that. Shipping has no console, so build a way out with `Quit Game`.

## In a team

- `.uasset` and `.umap` can't be merged: one person per file. Perforce locks on checkout if its typemap says `binary+l` for both; Git needs LFS with locks.
- Share `Config`, `Content`, `Plugins`, `Source` and the `.uproject`, not `Intermediate`, `Saved`, `DerivedDataCache`. Artists without a compiler need `Binaries`, too.
- In the template levels every actor is a file of its own in `Content/__ExternalActors__`. Without it the others open an empty level.
