# When something does not work

Ask for the first red line in the browser's console, and for the versions in `package.json`.

| What they see | Why | What to change |
| --- | --- | --- |
| Nothing, no error | The parent has no height | Give it one. Then look whether the thing stands behind the camera or is tiny |
| Nothing, and "R3F: Hooks can only be used within the Canvas component" | `useFrame`, `useThree` or a drei hook that uses them stands beside the Canvas instead of in it | Into a component of its own that stands inside |
| "Cannot read properties of undefined (reading 'ReactCurrentOwner')" or "...'S'" | fiber and React don't belong together | The table in `rules.md` |
| "window is not defined", hydration error | The scene is rendered on the server | Next.js in `rules.md` |
| "X is not part of the THREE namespace! Did you forget to extend?" | A class that fiber does not know, or HTML inside the canvas | `extend`, or drei's `Html` |
| The model is black | No light, or metal without anything to reflect | `Environment` |
| The model is there, but huge, tiny or beside the picture | Its own units and zero point | `Bounds` with `fit clip observe`, or `Center`. With OrbitControls add `makeDefault` to them |
| Colors washed out | Tone mapping or a texture in the wrong color space | Color textures in sRGB, all others not. With `EffectComposer`, add its `ToneMapping` effect as the last one, because it switches the normal one off. Light in `rules.md` |
| A color changes on all copies | They share a material | Clone it in `useMemo` |
| Only one copy of the model is visible | The same three.js object can be in the scene only once | `Clone`, or a character with bones through `SkeletonUtils.clone` |
| It jerks | `setState` in `useFrame`, or new objects in every frame | Refs. Vectors once outside |
| Faster on a screen with 120 Hz | Movement without `delta` | Times `delta` |
| Everything renders again when a button is pressed | The state lives above the Canvas | Lower down, or in a store with selectors |
| Shadows in stripes | Bias | `shadow-bias={-0.0005}`, and a smaller shadow camera |
| Flickering surfaces | Two at the same height, or `near` is too small | A millimeter apart. `near` 0.1 instead of 0.001 |
| A click also hits what is behind | Events go through | `event.stopPropagation()` |
| The page does not scroll on the phone | The controls take the finger | A CSS class on the Canvas with `touch-action: pan-y !important` (OrbitControls sets it to `none`), or controls only after a tap |
| "Too many active WebGL contexts" | One Canvas for each card in a list | One Canvas with `View` from drei, or pictures until somebody taps |
| The memory grows when changing pages | Things made by hand are not freed | `dispose` in the cleanup of the effect, `useGLTF.clear` for large models |

If the same fault comes back, look for its cause one step earlier instead of putting a second patch on top.
