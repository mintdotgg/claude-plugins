# When something does not work

After playing, open the **Message Log**, else the **Output Log**, and look for the first line with `Error:`. The same text is in `Saved/Logs` of the project. A link in the line leads to the node.

| What they see | Why | What to change |
| --- | --- | --- |
| "Accessed None trying to read ..." | A reference is empty: never set, the cast failed, nothing was found, or the thing is already destroyed | The line names Blueprint, graph and node. Fill the variable before that node runs, or put the `Is Valid` that has white pins into the wire. An `AND` protects nothing, it reads both sides |
| "This blueprint (self) is not a ..., therefore 'Target' must have a connection" | The node belongs to something else, and Unreal doesn't know which one | Pull a wire into **Target** from that thing: the component, the variable, or the `As ...` pin of the cast |
| "... was pruned because ...", and the value is 0 or empty | The node that delivers the value has white pins, but the white wire doesn't run through it | Put it into the white wire before the node that needs the value |
| A key does nothing | The mapping context was never added, the graph isn't in the character you play, or a menu left **UI Only** behind | `showdebug enhancedinput` in the console shows what is active. Then Input in `project.md`, or `Set Input Mode Game Only` when the menu closes |
| A cast always fails, without an error | The player is another Blueprint. In a variant it isn't `BP_ThirdPersonCharacter` | **Window, World Settings**, **GameMode Override**, its **Default Pawn Class**: cast to that one |
| One press counts many times | The wire is on **Triggered**, which fires in every frame | **Started** |
| A zone notices nothing, or `Event Hit` never comes | Overlap: one of the two has **Generate Overlap Events** off, or is on **Ignore** for the other. Hit: **Simulation Generates Hit Events** is off | Overlap: on for both, and the preset **Trigger** for the zone. Hit: on in the object that has the event |
| A door opens and closes by itself | Its own leaf touches the box | **Generate Overlap Events** off on the leaf |
| You walk through a model, or bump into air next to it | No simple collision, or one rough shape around all of it | **Alt C** in the level shows it, while playing `show Collision` in the console. Then step 4 under Free models in `project.md` |
| Glass is gray and solid | Nanite can't do translucent materials and shows Unreal's default one | Open the mesh, **Nanite Settings, Enable Nanite Support** off |
| The enemy stands still | No green floor under it, or it was spawned and has no controller | Press **P** in the level. No green: **Nav Mesh Bounds Volume** lower and larger, **Build, Build Paths**. Else **Auto Possess AI: Placed in World or Spawned** |
| The picture gets brighter and darker by itself, or a dark room isn't dark | Auto exposure | A **Post Process Volume** with **Infinite Extent (Unbound)**, **Min EV100** and **Max EV100** checked and on the same number |
| 15 frames a second | Mostly Lumen, shadows and resolution, sometimes a full **Event Tick** | `stat unit` first, it says which. **Viewport Scalability** to Medium helps at once. Then Light and speed in `project.md` |
| No templates in the Project Browser | Epic launchers before 0.132.0 left them out of 5.8 and 5.9 | In the launcher, the three dots beside **Launch**, then the entry about modules: add **Templates & Feature Packs** and **Engine Source** |
| A C++ change doesn't arrive, the editor crashes after it, or "modules are missing or built with a different engine version" | **Live Coding** after a change in a header, or C++ that was never compiled for this version | Close the editor, build **Development Editor** in Visual Studio or Xcode (**Yes** in the dialog does the same). If it fails, the first error counts |
| "UnrealBuildTool has banned the MSVC ... toolchains" | 5.9 refuses MSVC 14.51, which Visual Studio 2026 brings from 18.10 on, and 14.50 before 14.50.35723 | In the Visual Studio Installer, individual components: add the MSVC v14.50 LTSC toolset beside it |
| "unresolved external symbol" | The module of that class is missing in the `Build.cs` | The class's page in Epic's reference names it under **Module** |
| The finished game is black, starts in the wrong level, or something is missing in it | **Game Default Map** is empty or still the template's. Missing things are only loaded by name, so they weren't packed | **Project Settings, Maps & Modes**. Missing things: **Packaging**, open **Advanced**: **List of maps to include in a packaged build**, **Additional Asset Directories to Cook** |
| "Unknown Cook Failure" | That is only the last line | Look above it for the first `Error:`. Often it is a broken Blueprint that nobody uses: repair or delete it |
| Things are missing after tidying up | Files were moved outside Unreal | Move and rename only in the Content Browser. Then right-click the folder, **Update Redirector References** |

If the same fault comes back, look for its cause one step earlier instead of putting a second patch on top.
