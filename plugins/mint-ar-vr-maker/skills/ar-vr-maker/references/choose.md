# Which way

Three questions decide: what do people hold or wear, may they install something, and is looking enough, or do hands have to do something?

## By goal

| They want | Way | First result | Its limit |
| --- | --- | --- | --- |
| One thing in the customer's room, by link or QR code | A page with `model-viewer`: GLB for Android, USDZ for iPhone | An evening, if the model exists | Place, turn, scale. On iPhone no logic of your own |
| The same with your own logic, on iPhone too | 8th Wall's engine with three.js or A-Frame. It tracks the room through the camera picture | Three evenings | A free binary. Its license asks for credit and rules out paid products that live mainly from it. Projects that 8th Wall still hosts go offline after February 28, 2027 |
| A scene, tour or small game in a headset, by link | WebXR with three.js, React Three Fiber or A-Frame | Two evenings | Nothing on iPhone. On Vision Pro only fully virtual |
| Training or a game on Quest: hands, physics, offline, store | Unity, Godot or Unreal with OpenXR | An evening with the template, six to ten weeks until strangers can use it alone | Has to be installed |
| Something that feels at home on Vision Pro | SwiftUI and RealityKit | A volume in an evening | Needs a Mac with Apple silicon |
| A place around a web page on Vision Pro | The HTML element `model` and `requestImmersive()` | An evening | To look at, not to play in |
| A phone app that knows the room or labels a machine | Swift with RealityKit and ARKit, or Unity's **AR Mobile** template for both phones | Three evenings | Store, TestFlight or App Clip |

For a web page in a headset: A-Frame if they have never programmed (one HTML file), React Three Fiber if their site is in React, three.js otherwise.

## What works today (January 2, 2027)

| Device | WebXR in the browser | Without WebXR and without an app |
| --- | --- | --- |
| iPhone, iPad | None. Not in Safari 27, and the other browsers there use the same engine | AR Quick Look with USDZ. From iOS 27 the `model` element shows 3D on the page |
| Android phone with Google Play Services for AR | `immersive-ar` in Chrome and Samsung Internet, with hit test and anchors. Not in the browser inside other apps | Scene Viewer with GLB, out of order on most phones since October 2026 |
| Quest 3, 3S | `immersive-vr` and `immersive-ar`, with hands, hit test, planes and anchors that stay | |
| Quest 2, Quest Pro | The same, but Quest 2 shows the room in gray. No longer sold, and their last new system version comes in March 2027 | |
| Vision Pro, visionOS 27 | `immersive-vr` only, with look and pinch | Quick Look, `model` element, immersive environment |
| Headset with Android XR, such as Galaxy XR | `immersive-vr` and `immersive-ar` in Chrome, hands come first | |
| Windows PC with a headset | `immersive-vr` in Chrome and Edge | |
| Firefox, Safari on a Mac | None | 3D on the page |

A page checks with `navigator.xr?.isSessionSupported("immersive-ar")`, never by the name of the device.

## Which engine for an app

- **The one they know** beats every other reason.
- **Unity:** the most samples and ready parts, the templates **VR** and **Mixed Reality**, and Meta's own kits. The same project can go to Vision Pro, but anything beyond a flat window there is only for Unity Pro, Enterprise and Industry.
- **Godot 4.8:** free, small, quick to start. It exports to Quest and, as an immersive app, to Vision Pro (no C# there). Fewer ready parts: add the vendors plugin and XR Tools.
- **Unreal 5.9:** if the team already works in it. Much of what makes it look good on a PC is too heavy for a standalone headset. For Vision Pro, Epic's release notes still name visionOS 2.4. Run an empty project on the device before you promise anything.
- **Beyond Quest:** the same OpenXR project can go to Android XR, and to Valve's Steam Frame, which runs Android APKs. So give everything that only Meta has a fallback.

## Page or app on Quest

Start with a page: changes are live at once, and a link is all people need. Packaged as a web app (PWA), it can go into Meta's store and opens straight into VR, without a tap. Move to an app when it has to run without a network, when hundreds of things move and collide, or when it has to follow a QR code.

## What people get wrong

- **A headset app for customers at home.** They have phones. Put the product on the phone first, and the headset in the shop or at the trade fair.
- **An app where a link would do.** Every installation loses people. Inside a company, ask first how apps get onto the headsets. A web page needs only its address. Meta no longer sells its management service for companies: the licenses have been free since February 2026, and support ends on January 4, 2030. A private release channel holds 200 testers, up to 2,500 if you raise the limit.
- **Controllers only.** Meta VR Glasses come in spring 2027 with eyes and hands as the main input, controllers sold separately, and a smaller view: 70 by 66 degrees. Keep what matters within 58 by 54 degrees, and plan every action for bare hands.
- **Every device at once.** Finish it on one device, then carry it over. Sizes, models, texts and steps move along. Input and placing are written again.

## Ten times bigger than it sounds

Several people who see the same thing in one room. Tracking something that moves. Other people's faces and bodies. A photorealistic hall on a standalone headset. Payments. Each time, say what would be enough at first: one person, an object that stands still, a good voice, baked light, a link to the shop.
