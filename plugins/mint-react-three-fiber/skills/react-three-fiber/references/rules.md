# Rules

## Versions that belong together

| React | fiber | drei | rapier | postprocessing |
| --- | --- | --- | --- | --- |
| 19 | 9 | 10 | 2 | 3 |
| 18 | 8 | 9 | 1 | 2 |

React 19.3 needs fiber 9.8 or newer. `@react-three/postprocessing` 3 needs fiber 9.7 or newer, and the package `postprocessing` beside it.

`three` and `@types/three` have the same number in the middle. Two versions of three in one project cause faults that nobody understands: look with the package manager's own list which packages bring it.

## Next.js

- The file with the `Canvas` begins with `"use client"`, and the page loads it through `next/dynamic` with `ssr: false`. In the App Router that call itself has to stand in a client component.
- No `window` outside of effects.
- Models in `public/`, called from `/models/name.glb`.

## A canvas needs a height

It fills its parent. If that has no height, the canvas has none. Give the parent `height` or `aspect-ratio`, and the same box to the placeholder.

## Light in three lines

`Environment` gives light and reflections, one `directionalLight` with shadows gives direction, `ContactShadows` puts the thing on the ground. Presets of `Environment` come from somebody else's server: for a real site save an HDR of 1K into `public` and name it with `files`, starting with a slash: `/studio.hdr`. Colors: leave `ACESFilmic` and sRGB as fiber sets them. If a brand color has to be exact, use `meshBasicMaterial` with `toneMapped={false}`. On a material that takes light, `toneMapped={false}` or `flat` only brings it closer.

## Loading

- `useGLTF(path)` in `Suspense`, `useGLTF.preload(path)` outside of the component.
- The same file is loaded once and **shared**. If you change a material, it changes everywhere.
- Files with Draco or Meshopt work with `useGLTF` as they are. For Draco it fetches a decoder from Google's server; to avoid that, put the decoder into `public` and set its path with `useGLTF.setDecoderPath`. WebP textures keep files small and need nothing more. KTX2 textures need a `KTX2Loader`, set in the fourth argument of `useGLTF`.
- To reach single parts: `nodes` and `materials` from `useGLTF`.

## Fast on phones

1. `dpr={[1, 2]}`. Nobody sees a difference above 2.
2. `frameloop="demand"` when nothing moves by itself. Then the phone rests, and `invalidate()` draws once more.
3. Draw calls before triangles: 100 calls with 200,000 triangles run better than 1,000 calls with 20,000. `gl.info.render` tells both.
4. One light with shadows. `BakeShadows` when nothing moves.
5. Off the screen: stop. An IntersectionObserver that sets `frameloop` to `"never"`, and back to what it was when the scene is in view again.
6. Postprocessing last, and on phones only if the rest runs at 60.

## Reach everybody

- `prefers-reduced-motion`: nothing turns by itself.
- The canvas gets a label that says what it shows, and the buttons beside it are real buttons.
- No WebGL: check for it before you show the Canvas, and show a picture if it is missing. Put an error boundary with the same picture around the Canvas. The `fallback` prop alone isn't enough, browsers show it only when they don't know canvas at all.
