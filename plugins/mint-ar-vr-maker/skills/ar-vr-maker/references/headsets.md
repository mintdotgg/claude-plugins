# Apps for the headsets

## Quest: setup

**Unity** (LTS today: 6.7, 6.3 and 6.0. Meta VR Glasses need 6.6 or newer, so start with 6.7):

1. In the Hub, the template **Mixed Reality** (the room stays visible) or **VR**.
2. **File, Build Profiles, Meta Quest, Switch Platform**, and install the package Unity OpenXR: Meta when it asks. Before Unity 6.1 choose **Android**.
3. **Edit, Project Settings, XR Plug-in Management**, tab **Android**: **OpenXR** and the **Meta Quest feature group**. Under **OpenXR** switch on each feature you use and add **Oculus Touch Controller Profile**.
4. Developer mode: join or create a developer organization at Meta, verify the account, then flip the switch in the Meta Horizon app on the phone. Plug in the cable, choose **Always allow from this computer** in the headset, then **Build And Run**.

Ready parts in the XR Interaction Toolkit: `XRGrabInteractable`, `XRSocketInteractor` (a place where things snap in), `TeleportationAnchor`, `SnapTurnProvider`, `TunnelingVignetteController`. Its sample XR Interaction Simulator replaces the headset at your desk. Meta's SDK has its own rig: use one of the two.

**Hands in Unity:** the package XR Hands, and under **OpenXR** the features **Hand Tracking Subsystem** and **Meta Hand Tracking Aim**. Start from the toolkit's sample Hands Interaction Demo.

**The real room in Unity:** the feature **Meta Quest: Camera (Passthrough)**, an `ARCameraManager` on the camera, its background **Solid Color** with alpha 0. In URP, **HDR** and post-processing off.

**Godot 4.8:** in the project settings **XR, OpenXR, Enabled** and **XR, Shaders, Enabled**, renderer **Mobile** (before 4.7 **Compatibility**). `XROrigin3D` with an `XRCamera3D` and two `XRController3D` under it, `use_xr` of the viewport on. Android export with **Use Gradle Build**, **XR Mode** **OpenXR** and the vendors plugin. For the real room: `environment_blend_mode` to alpha blend, `transparent_bg` on.

**Unreal:** the Virtual Reality template with the Meta XR plugin. Forward Shading, MSAA, Instanced Stereo and Mobile Multi-View on, Mobile HDR off.

## Quest: budgets

| Per frame | Quest 2 | Quest 3 and 3S |
| --- | --- | --- |
| Draw calls, most apps | 200 to 300 | 400 to 600 |
| Draw calls, many figures | 80 to 200 | 200 to 300 |
| Draw calls, quiet puzzles | 400 to 600 | 700 to 1,000 |
| Triangles | 750,000 to 1 million | 1.3 to 1.8 million |

Measure in the headset with OVR Metrics Tool, not in the editor.

**Before the store:** a picture that follows the head within 4 s, never below 60 frames for long in a 45-minute test, a pause when the system asks for it, a clean switch between hands and controllers, an APK under 1 GB.

## Vision Pro

A Mac with Apple silicon and Xcode 27: **File, New, Project, visionOS, App**, with a window or a volume as the first scene. Without the device it runs in **Device Hub**, which replaced Simulator: the pointer is the eye, a click is the pinch.

- **Window** for text and menus: opens about 2 m away, 1280 by 720 points. Text 17 points, never under 12. Button centers at least 60 points apart.
- **Volume** for a thing people walk around: `.windowStyle(.volumetric)` and `.defaultSize(width: 0.6, height: 0.5, depth: 0.6, in: .meters)`. What sticks out is cut off.
- **Immersive space** for the whole room: `ImmersiveSpace(id: "room")` with `.immersionStyle(selection:in:)`: `.mixed`, `.progressive` or `.full`. Open it with `openImmersiveSpace`, one at a time. In the last two everything fades once the head is 1.5 m from its start. So bring things to the person.

**RealityKit:**

- `Model3D(named:)` shows a thing, `RealityView` is for everything that reacts.
- People lift it, turn it and pass it from hand to hand with `.manipulable()` on the view or `ManipulationComponent.configureEntity(entity)` on an entity (from visionOS 26). When they let go it flies back, unless the component's `releaseBehavior` is `.stay`.
- A tap arrives only with `InputTargetComponent` and `CollisionComponent` on the entity and `.targetedToAnyEntity()` on the gesture.
- ARKit (hands, planes, objects) gives data only on the real device and in an immersive space, and needs `NSHandsTrackingUsageDescription` or `NSWorldSensingUsageDescription`. Ask each provider for `isSupported`.
- Stay under 250 draw calls and 250,000 triangles next to other apps, 500 and 500,000 alone in an immersive space.

**In Safari:** `<model src="hall.usdz" stagemode="orbit">` can be turned with the hand. If `document.immersiveEnabled` is true, `requestImmersive()` on that element, called in a click, opens it around the person in its real size, with zero at the feet. On the page it is fitted to its box, so set `entityTransform` again on `immersivechange`.

**Unity:** **XR Plug-in Management, Apple visionOS, App Mode**: Metal for an existing VR game, RealityKit for volumes. Packages 2.x go with Unity 6.0, 3.x with 6.3, 4.x with 6.7. **Godot:** export for visionOS with **App Role** **Immersive**. With a near plane under 0.1 on the camera nothing is drawn.

## From GLB to USDZ

- **Mac, the short way:** Preview on macOS 27 opens the GLB. **File, Export**, format **USDZ**.
- **Blender:** import the GLB, then **File, Export, Universal Scene Description** with a file name that ends in `.usdz`, and **Convert Orientation** on (forward -Z, up Y). For a figure that moves: choose its clip in the **Action Editor**, set the end frame to its last one, and switch on **Animation** in the export.
- **Apple's command tools** (tried with macOS 27): `usdextract` takes the GLB apart, `usdzip` packs the result with its option `--arkitAsset`, `usdchecker` with `--arkit` tests it. Don't start with `usdcat`: the textures stay behind in the GLB, and the test fails. Only the first clip comes along, and in the free figures that is a still pose.
- **Smaller:** `usdcrush` saves a lot, but its normal setting is for the newest systems, and its file fails the same test. For a public page shrink the textures in the GLB instead.
