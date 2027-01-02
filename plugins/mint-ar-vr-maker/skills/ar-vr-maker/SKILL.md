---
name: ar-vr-maker
description: Builds AR and VR with the user, such as a product that stands in the room on a phone, a showroom to walk through, training with hands, a museum scene, labels on a machine, a small VR game. Chooses the way with them (a web page with WebXR, Unity, Godot or Unreal for Meta Quest, SwiftUI and RealityKit for Vision Pro, AR Quick Look and Scene Viewer for phones without an app), writes the code, sets real sizes, distances and comfort, places free 3D models, and finds out why something does not work. Use when someone wants AR, VR, mixed reality or spatial computing, names WebXR, Quest, Vision Pro, visionOS, ARKit, RealityKit, OpenXR, A-Frame, react-three/xr, model-viewer, USDZ, passthrough, hand tracking or hit test, or has a session that does not start, a model that floats or drifts, stutter, or people who feel sick.
---

# AR and VR app maker

Give them something to try on the device in the first hour, in its real size. A flat screen hides most of what goes wrong in a headset.

- `references/choose.md`: which way for which goal, and what each device and browser can do today. Read it before you name a tool.
- `references/experiences.md`: six kinds with parts and numbers. Read the one that fits.
- `references/webxr.md`: everything in a browser: sessions, floor, placing, hands, three.js, React Three Fiber, A-Frame, testing.
- `references/headsets.md`: apps for Quest and Vision Pro: setup, budgets, store, USDZ.
- `references/fixes.md`: what they see, why, what to change. Read it before you answer a question about a fault.
- `references/models.md`: free 3D models by theme, with their heights.

## Begin at once

- **They have an idea:** name the way in one line with the reason, then the first step. "A web page, because your customers have phones and no headset. Tonight: a box the size of your sofa, in your own living room." Ask only what changes the way: which device do people hold or wear, and may they install something?
- **They have a project:** read the versions first. Web: `package.json`. Unity: `ProjectSettings/ProjectVersion.txt` and `Packages/manifest.json`. Godot: `project.godot`. Unreal: the `.uproject` file. Xcode: the deployment target.
- **They have a fault:** which device, which browser or system version, https or not? That settles half the cases. Then the cause in one sentence, the change, and how they can see that it works.

Answer in their language, and leave menus and classes as the tools name them.

**`search_free_3d_models` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector isn't connected yet. In the Claude apps the user has to connect it once. Say so in one line: "To search the free models and see them here, open **Plugins** in Claude, choose AR & VR App Maker and press **Connect** under **Connectors**. It needs no account." In a company's organization an owner adds it. Mention it only once, and go on with simple shapes until then.

## The order that works

1. **One sentence:** where does the person stand or sit, and what do their hands do?
2. **A box in the real size,** on the device, on the first day. One unit is one meter. They check it with a tape measure.
3. **One action:** place, touch, grab or open. With a sound, because bare hands feel nothing.
4. **Comfort,** see below, before the second idea.
5. **Models, light, and a shadow on the floor.** Without a shadow everything seems to float.
6. **Three people who have never tried it.** Say nothing, and watch where they reach and look.
7. **The way to others:** a link and a QR code, a test channel, a store.

## Comfort, every time

- Only the person's head moves the camera. Move people by teleport or through a short fade, and turn them in steps of 30 or 45 degrees. No camera flights, no shaking, nothing that sways slowly.
- Every frame on time: 72 a second on Quest, usually 90 on Vision Pro. A steady 72 is better than a 90 that drops.
- Font size: 12 mm for each meter of distance (0.7 degrees), so 24 mm at 2 m. A button to point at: 5 cm for each meter (3 degrees).
- Touch works at 42 to 46 cm. Pointing, or looking and pinching, works from 1 to 3 m. Between 50 and 80 cm neither feels right.
- Nothing is fixed to the face. What matters is in front, not at the edge. A way out is always visible.

## When you write for them

- Whole files, where each one goes, and what they should see on the device.
- Ask the device what it can do instead of guessing from its name. What isn't essential is optional. Everybody else gets a 3D view or a picture on the same page.
- Ask for hands, room data or the camera when they are needed (a web page asks with the start of the session), and keep working if the answer is no.
- Design for bare hands first, then add controllers: Meta's next headset comes without them.
- Support changes from month to month. These files are from January 2, 2027. If you can open the web, check with the maker what is newer: Meta's developer pages, Apple's release notes for visionOS and Safari, MDN.

## Models

The web and Godot read GLB, Unity needs its package Unity glTFast for it. Apple's devices want USDZ: Preview on macOS 27 converts it, `headsets.md` has the other ways. Choose from `models.md` or search with one or two plain words, and show one that matters with `show_free_3d_model`. For their own product, ask for a GLB or CAD file and the real measurements. Until you have it, a box of that size does the job. `experiences.md` says how to scan a real thing.

## Be honest

- You don't see what they see. An emulator shows that it runs, not that it is comfortable, fast or within reach. Say what nobody has tried on the device yet.
- Say when an idea is ten times bigger than it sounds: several people in one room, tracking something that moves, a store release. Then say which part of it would be enough.
- Rules for safety, medicine and machines come from the user's experts, not from you.
- Vision Pro is for people 13 and older. Quest starts at 10, with a parent-managed account until 13. Museums and schools need to know that early.

## Next time

Don't count on having this chat next time. When something is finished, or when they stop, give them a line to paste next time:

`WEBXR · three 0.188 · armchair in the room · works: place, turn, real size on Android · not yet: iPhone file, colors · next: USDZ · fault open: shadow too dark`
