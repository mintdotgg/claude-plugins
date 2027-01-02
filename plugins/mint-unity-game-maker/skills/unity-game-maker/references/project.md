# A project today

## Layout

`Assets/Game` for what is yours, with `Scripts`, `Prefabs`, `Scenes`, `Data`, `Models`, `Audio`. What comes from the store stays where it lands. Git from the first day, with Unity's own ignore list, or the folder `Library` gets in.

## Physics

- **CharacterController** for characters that the player controls. It isn't pushed and doesn't tip over. Gravity you add yourself.
- **Rigidbody** for what falls and rolls. Push it in `FixedUpdate`; never set the Transform at the same time. **Interpolate** on, if a camera follows it.
- **Trigger** for what only notices: coins, doors, goals. Unity reports the contact only if one of the two objects has a Rigidbody or a CharacterController.
- **Layers** for things that should not touch: bullets and the one who fires them. **Project Settings, Physics, Settings, Shared, Layer Collision Matrix**.
- Scale of an object with a collider: the same on all three sides.

## Input

Unity 6 begins with the **Input System**: a file with actions, `Move`, `Look`, `Jump`, for keyboard and gamepad together. Old answers use `Input.GetAxis`. In a project that is set to the new one only, that gives an error. Look in **Project Settings, Player, Other Settings, Active Input Handling** before you write.

## Camera

Cinemachine 3 (Unity 6): a **CinemachineCamera** with a **Tracking Target** and a **Position Control** (**Third Person Follow**, **Orbital Follow** or **Follow**), and a **CinemachineBrain** on the real camera. Without a Position Control it doesn't move. In Cinemachine 2 the same is called CinemachineVirtualCamera. For a small game 15 lines in `LateUpdate` are enough.

## Free models

1. Open the Package Manager: **Window, Package Management, Package Manager** (in Unity 6.0 **Window, Package Manager**). Press **+**, choose **Add package by name** and enter `com.unity.cloud.gltfast`, if it isn't there yet.
2. The `.glb` files into `Assets/Game/Models`. They have their right size and stand on the ground at height 0.
3. Drag one into the scene and add a **BoxCollider** or **CapsuleCollider** to its top object. Then set **Center** and **Size** (or **Height** and **Radius**) until the green outline fits. A **MeshCollider** is only for what stands still, and it goes on the child object that has the **Mesh Filter**. For trees a capsule in the middle.
4. Make a prefab of it, and place that.
5. Characters come with their animations as clips. Make an **Animator Controller** with idle and run and one number, `speed`, between them.
6. What never moves: **Static**. Many of the same kind: use the same prefab and the same material. URP then draws them cheaply by itself (SRP Batcher). **Enable GPU Instancing** has no effect there.

## Light

URP, one Directional Light with soft shadows, a **Volume** with Tonemapping (ACES or Neutral) and a little Bloom, with **Post Processing** switched on at the camera, and a sky. For sharper shadows, lower **Max Distance** under **Shadows** in the URP asset, from 50 to 30 for example. Interiors: bake.

## Data and saving

What the game knows about its things (prices, damage) in **ScriptableObjects**. What the player has done as JSON in `Application.persistentDataPath`, with a number for the version. `PlayerPrefs` only for volume and the like. ScriptableObjects don't save anything in a finished build.

## A build

**File, Build Profiles**. The scenes have to be in the list, the first one is the one that starts. For the web: compression Gzip or Brotli needs a server that says so, otherwise switch on **Decompression Fallback**. For your own Android phone you need no keystore, Unity signs with a test key. For the store, make your own keystore and keep a copy in a safe place. Try **Development Build** first: it shows errors on the screen.
