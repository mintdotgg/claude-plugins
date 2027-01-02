# Six kinds

Lengths in meters. Eyes are 1.6 high when standing and about 1.2 when sitting, a door is 2.1, a table 0.75, a workbench 0.9 to 1.0. Without a step people reach about 0.6. Expect half of them to sit, so nothing should need standing unless that is the point. The numbers are a start: try them on the device.

## Product in the room
- **For:** a shop, a catalog, a sticker on the box. **Way:** a page with `model-viewer`.
- **Parts:** a page with the 3D view, a button "See it in your room", a GLB, a USDZ for iPhone. On a computer, a QR code that opens the same page on the phone.
- **First:** a plain box in the exact size, placed beside the real thing. `webxr.md` says how to write one as text. AR never opens by itself, it takes one tap on the page. So make the button the largest thing there.
- **No model yet:** Apple's free app Reality Composer scans the real thing on an iPhone Pro (12 Pro or newer) and gives a USDZ. Blender makes the GLB from it. Thin legs, glass, shiny metal and plain white surfaces come out badly. Somebody has to model those from photos and measurements.
- **Numbers:** 30,000 to 50,000 triangles, 100,000 at most. Textures up to 2048, file under 10 MB. Zero point in the middle of the base, front toward +Z. Scaling off (`ar-scale="fixed"`), so that nobody shrinks the sofa until it fits.
- **Goes wrong:** a shadow baked into the model. Scene Viewer draws its own.

## Showroom to walk through
- **For:** a kitchen, a house, an exhibition. **Way:** WebXR, or Unity if it has to shine.
- **Parts:** rooms in real size with baked light, five to eight spots to jump to, one short text at each, a color or material to choose, a button back to the start.
- **First:** gray walls and three spots. Ceiling 2.5, doors 0.9 by 2.1.
- **Numbers:** spots 2 to 4 apart, a fade of 0.2 s, turns of 30 or 45 degrees. For people who want to glide: 1.4 m a second, at full speed at once, with the edges of the view darkened.
- **Goes wrong:** gliding is the only way to move, and people feel sick. Or everything is a little too small, because nobody checked it against a door. On Vision Pro the room has to come to the person: see the 1.5 m in `headsets.md`.

## Training with hands
- **For:** a machine, an assembly, first aid. **Way:** an app for Quest, hands first.
- **Parts:** a bench whose height fits the person, tools to grab, places where they snap in, a sound for each right step, one round without help, a result.
- **First:** one tool and the place where it belongs.
- **Numbers:** five to nine steps in 5 to 10 minutes. Everything within 0.6. Snap in at 5 cm and 20 degrees. Buttons 22 mm or larger, 12 mm between them, 7 mm deep.
- **Goes wrong:** the cameras lose a hand behind the other one, and the grip opens. So no step with crossed hands, and a dropped tool returns to its place after 2 s. Force and a fine touch can't be trained this way. Say so.

## Seated story
- **For:** a museum, history, a brand. **Way:** WebXR at home, an app in the museum.
- **Parts:** three to six scenes, a voice, one thing in each that matters, cuts through black. Nobody is moved.
- **First:** one scene with its voice, 40 s long.
- **Numbers:** 4 to 8 minutes in total. The main thing 1.5 to 5 m away and within 30 degrees to each side. Captions of two lines with 32 characters, about 1 m away.
- **Goes wrong:** people look the other way. Sound from the right spot first, then light, then wait until they look. The next scene starts when they have seen it, not after a fixed time. In a museum the staff hands out the headsets: the story starts when one is put on and begins again for the next person, without a menu.

## Small game in the room
- **For:** a fair, a party, a first game. **Way:** WebXR with `immersive-ar`, or Unity's **Mixed Reality**.
- **Parts:** the real room seen through the cameras, targets that come toward the player, hands or controllers, a score on the wall, and "again" with one touch.
- **First:** one target that bursts with a sound when it is touched.
- **Numbers:** a free area of 2 by 2. Targets 0.4 to 0.7 from the chest, 0.8 to 1.7 high, in the front half of the circle. Rounds of 60 to 90 s, at most 15 targets at once.
- **Goes wrong:** somebody walks into the table. Ask for free space before the start, and never make people step back, run or duck quickly.

## Label on a real thing
- **For:** a machine, an exhibit, a repair.
- **Parts:** a way to find the thing, labels beside it, and one large label at a time.
- **Ways to find it:** Vision Pro (visionOS 2) and iPhone (iOS 27) recognize a rigid object by a file that Create ML trains from its USDZ. A file trained with Xcode 27 works only from visionOS 27 and iOS 27 on. Quest 3 and 3S read a QR code through Meta's MR Utility Kit in Unity. On a web page the person points at the spot and an anchor keeps it there, on Quest even until the next visit (`anchor.requestPersistentHandle()`, later `session.restorePersistentAnchor(id)`, up to eight per site).
- **First:** one label at a spot that somebody sets by hand. That is often enough.
- **Numbers:** at most five labels in view, 10 to 20 cm beside the part with a thin line to it. Font size as in `SKILL.md`. The label turns toward the person but stays upright.
- **Goes wrong:** the thing is moved. Quest follows QR codes slowly, so put the code on something that stands still, large and without a logo in it. On Vision Pro, reading QR codes needs a permission that Apple gives only to organizations.
