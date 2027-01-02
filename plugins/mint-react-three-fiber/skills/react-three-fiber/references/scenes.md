# Six scenes

Lengths in meters, angles in degrees unless it says radians. Three.js wants radians.

## Product viewer
- **For:** a shop, a landing page. One thing that one wants to see from all sides.
- **Parts:** `Canvas` with `camera` at field of view 35; `Environment` with a studio preset; `ContactShadows` right under the thing; `OrbitControls` with `enablePan` off, and `enableZoom` off too if the page scrolls; otherwise distance between 1.2 and 3 times its size. Angle from above 30 to 88 degrees.
- **Numbers:** a small field of view makes products look expensive, a large one makes them look like a toy. The thing fills 70 percent of the height. Shadow opacity 0.4, blur 2.
- **Movement:** it turns slowly until somebody touches it, then never again by itself.
- **Goes wrong:** on a phone the canvas takes the finger that wants to scroll the page. Give the Canvas a CSS class with `touch-action: pan-y !important`, because OrbitControls sets it to `none`. Then let it turn only sideways: `minPolarAngle` and `maxPolarAngle` the same.

## Configurator
- **For:** colors, materials, parts.
- **Parts:** the viewer, plus one object of state outside the canvas: fabric, legs, size. The scene reads it, the buttons write it, and the address of the page carries it, so that one can share a choice.
- **How:** look for the mesh by its name in the loaded model, give it a material of its own (`clone`), change `color` or `map`. Don't load a new model for each color. Parts that are exchanged are single models with the same zero point.
- **Goes wrong:** two products on one page change together, because they share a material. Clone it.

## First screen of a page
- **For:** the first two seconds.
- **Parts:** the headline as HTML, the scene beside or behind it, one model that says what this is about.
- **Numbers:** ready in under 2 s on a phone: at most 1 MB of model. The code for 3D alone is about 250 KB compressed, so load it after the text. Movement at most 5 degrees toward the pointer, on phones none.
- **Goes wrong:** the page waits for the scene. Load it after the text, with a still picture in its place.

## Story while scrolling
- **For:** how something is built, what is inside.
- **Parts:** `ScrollControls` with `pages`; call `useScroll` in the component and read its `offset` inside `useFrame`. Or a canvas that stays in place behind normal HTML while the page's own scroll position drives it. The second is better for reading and for search engines.
- **Numbers:** one thought for each screen, four to seven of them. Move the camera or the parts, not both at once.
- **How:** positions for each stop in a table, and in between `THREE.MathUtils.damp` toward the goal. So it doesn't jerk when somebody scrolls quickly.

## Room or small world
- **For:** a portfolio, an exhibition, a map.
- **Parts:** ten to thirty models, one light with shadows, `Html` or an HTML card for what one clicks.
- **Numbers:** under 100 draw calls on a phone. Things that stand many times: `Instances`, or `Merged` if they have several parts. Shadow map 1024, its camera just as large as the scene.
- **Movement:** click leads the camera there, a button leads back. No free flying.

## Small game
- **For:** a break on a site, a campaign.
- **Parts:** `@react-three/rapier` (version 2 for React 19, 1 for React 18), `KeyboardControls` and touch buttons, a store outside React's state for what changes each frame.
- **Numbers:** figures 1.8 high, gravity -20, a round of one minute.
- **How:** move bodies with a velocity or an impulse, not by setting their position; only a restart may set it. The camera follows with `THREE.MathUtils.damp`. `colliders="hull"` for most things, cuboids for floor and walls, `trimesh` only for what stands still.
