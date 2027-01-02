# In the browser

Versions today: three 0.188, `@react-three/fiber` 9 with `@react-three/xr` 6, A-Frame 1.8, `@google/model-viewer` 4.

## Before the first line

- **https** or `localhost`. On other addresses, such as 192.168.1.20, `navigator.xr` does not exist. Any host with https will do, such as GitHub Pages.
- Call `requestSession` only in a click or tap, as the first thing there. Load models before.
- `requiredFeatures` holds only what the scene can't do without: one missing feature or refused permission, and nothing starts. Hands and the rest go into `optionalFeatures`.
- In an iframe: `allow="xr-spatial-tracking"`. The preview in a chat or editor is such a frame, so open the page on its own.

## One thing in the room

`<model-viewer src="chair.glb" ios-src="chair.usdz" ar ar-modes="webxr quick-look" ar-scale="fixed" camera-controls alt="Armchair">` opens WebXR on Android and AR Quick Look on iPhone. Google's Scene Viewer is left out: on most phones it has closed at once since October 2026. Without `ios-src` it makes the USDZ itself, without animations. `ar-placement="wall"` is for pictures and shelves. `getDimensions()` returns the size in meters. Keep Draco, Meshopt, KTX2 and WebP out of this GLB: Scene Viewer won't take them when it is back.

**A box for tonight:** write it as a `.gltf` text file: one cube, its data as base64, `scale` set to width, height and depth, moved up by half its height. It works as `src`, on iPhone too without `ios-src`.

Without the library on iPhone: a link with `rel="ar"` to the USDZ, with one picture inside and nothing else. `#allowsContentScaling=0` at the end of the address keeps the real size. The server has to send the type `model/vnd.usdz+zip`.

## Where zero is

- `local`: near the head at the start. For sitting and for phones.
- `local-floor`: on the floor below the person. For headsets. On a phone this height is a guess, so take it from the hit test.
- `bounded-floor`: with the edge of the free area. `unbounded`: for walking far, it drifts.

three.js uses `local-floor`, but its `ARButton` switches to `local`: a chair at height 0 then hangs in the air.

## three.js

1. `renderer.xr.enabled = true`, and `renderer.setAnimationLoop(draw)` instead of `requestAnimationFrame`.
2. `XRButton.createButton(renderer, { optionalFeatures: ["hit-test", "anchors", "hand-tracking"] })`: AR wherever it exists, on Quest too, otherwise VR. For a purely virtual scene take `VRButton`.
3. The headset controls the camera. To move the person, move a `Group` that holds the camera and the controllers.
4. A sky, a floor or a picture as `scene.background` covers the real room. Hide them on the event `sessionstart` of `renderer.xr` if `renderer.xr.getEnvironmentBlendMode()` is not `opaque`.
5. `getController(i)` is the ray, `getControllerGrip(i)` what the hand holds, `getHand(i)` the joints. `select` comes from trigger, pinch and tap alike: build on it.

**Placing:** once per session call `session.requestReferenceSpace("viewer")`, then `session.requestHitTestSource({ space })` with it. In each frame take `frame.getHitTestResults(source)` and show a ring at the first hit. A hit is valid only in its own frame, so on `select` just set a flag. In the next frame put the model at the hit and call `hit.createAnchor()`. Then read `frame.getPose(anchor.anchorSpace, renderer.xr.getReferenceSpace())` in each frame, or it drifts away.

## React Three Fiber

- `createXRStore()`, a button that calls `store.enterAR()`, or `store.enterVR()` where there is no AR (Vision Pro), and `<XR store={store}>` directly in the `Canvas`. `Suspense` goes inside `XR`.
- `XROrigin` moves the person, `TeleportTarget` is where they can jump, `useXRHitTest` finds surfaces, `useXRAnchor` with `XRSpace` holds things. `onClick` works with mouse, hand and controller.
- Wrap OrbitControls in `IfInSessionMode` with `deny={["immersive-ar", "immersive-vr"]}`, sky and floor in one with `deny="immersive-ar"`.
- It asks for the highest frame rate. If that is too much: `frameRate: "low"` in the store.

## A-Frame

- `<a-scene xr-mode-ui="XRMode: xr" webxr="optionalFeatures: hit-test" ar-hit-test="target: #chair">`. Without `XRMode: xr` only the VR button appears.
- `hide-on-enter-ar` on sky and floor. `hand-tracking-grab-controls="hand: right"` on an entity, `grabbable` on things.

**A bigger web app for Quest:** Meta recommends its Immersive Web SDK (`@iwsdk/core`, on three.js). Grabbing, walking, physics and room surfaces are ready parts.

## Vision Pro

Until somebody pinches there is no input, so no ray and no highlight. The pinch brings an input with the `targetRayMode` `transient-pointer`, and it disappears again. Its ray starts between the eyes, so hang what people hold on the grip. With `hand-tracking` on, the hands are 0 and 1 and the pinch is 2 or 3: listen to all four.

## Text and buttons

HTML on top (`dom-overlay`) exists only on phones. In a headset, text stands in the scene: `troika-three-text`, or `@react-three/uikit` in React. Font size in meters is the distance times 0.012. A button to point at is 5 cm wide for each meter (3 degrees).

## Fast enough

A safe start for Quest: 150 draw calls and 500,000 triangles in `renderer.info.render`. three.js draws once per eye, so 75 separate meshes already make 150 calls. Merge what stands still, use `InstancedMesh` for what repeats, one light with shadows, KTX2 textures, no postprocessing. Before the session starts, `renderer.xr.setFramebufferScaleFactor(0.8)` is faster, 1.2 sharper. On Quest `session.updateTargetFrameRate(72)`.

## Trying it out

- **Without a headset:** React Three Fiber has an emulator, by itself on `localhost` or with **Cmd/Windows + Alt + E**. Elsewhere add `iwer` and `@iwer/devui`. The extension Immersive Web Emulator is no longer maintained.
- **Quest and Android:** developer mode, a USB cable, and the inspect page of Chrome on the computer. **Port forwarding** there opens your `localhost` port on the device, and you see its console.
- **Vision Pro:** Safari in Xcode's simulated device. Real hands only on the device.
