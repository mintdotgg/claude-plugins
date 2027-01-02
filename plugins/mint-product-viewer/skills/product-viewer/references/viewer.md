# The viewer

For model-viewer 4.4.0 (October 2026). Shopify's built-in viewer is older, see `shops.md`.

## A start that nearly always fits

- Attributes: `src`, `poster`, `alt`, `camera-controls`, `touch-action="pan-y"` (the page still scrolls on a phone), `shadow-intensity="1"` (the default is 0, and the thing floats), `max-camera-orbit="auto 95deg auto"` (nobody looks at the underside), `ar`, `ar-scale="fixed"` (nobody shrinks the sofa until it fits).
- CSS: `display: block`, `width: 100%` and a height, for example `height: min(100vw, 560px)`. Without `display` the page jumps when the script arrives, without a size the viewer is 300 by 150 pixels.
- The library loads once per page, as a script with `type="module"`: from the shop's own files, or from Google's library host, path `ajax/libs/model-viewer/4.4.0/model-viewer.min.js`. It weighs about 290 KB compressed.

## Picture first

- **High on the page** a viewer slows down the photos on a phone. Show a picture and a button "Turn it in 3D", and let the tap load everything: `await import(address)` for the library, then `viewer.dismissPoster()`. The viewer has `reveal="manual"`, picture and button have `slot="poster"`. Hide the rest until then: `model-viewer:not(:defined) > :not([slot="poster"]) { display: none }`. The AR button comes with the library, too.
- **Further down** it may load by itself. The file starts when the viewer comes into view.
- A picture with `slot="poster"` is there before the script (`width: 100%; height: 100%; object-fit: contain`). The attribute `poster` has no effect then.
- The poster shows exactly the view in which the model starts, or the picture jumps. Take it from the viewer after `load`: `toBlob({idealAspect: true})`, or from the Model Editor on model-viewer's website.

## Camera and light

- `camera-orbit="30deg 75deg 105%"` is the angle around, the angle from the top and the distance.
- `min-camera-orbit` and `max-camera-orbit` win over the start value. If a camera setting does nothing, look there first.
- `disable-zoom` when the mouse wheel has to move the page, `disable-pan` for a single product.
- `auto-rotate` starts again after each touch. Remove it at the customer's first `camera-change`, and leave it out with `prefers-reduced-motion`.
- If colors count, leave light, `exposure` and `tone-mapping` (`neutral`) alone. A picture as environment tints the product.

## What counts for which product

| Product | What decides | So |
| --- | --- | --- |
| Sofa, table, cabinet | Does it fit? | AR with `ar-scale="fixed"`, and the size as text |
| Lamp | On and off | A second variant with a glowing shade (emissive). AR knows floor and wall, no ceiling: show the height in a photo |
| Picture, mirror, shelf | Its size on the wall | `ar-placement="wall"`. The back of the model points to negative Z |
| Watch, jewelry | Details | `min-field-of-view="5deg"` lets people come much closer. Texture 2048 for the face |
| Shoes, bags | Every side, the sole too | No lower limit for the camera, a variant for each SKU |
| Glass, bottles | Clear glass | The automatic file for the iPhone makes `KHR_materials_transmission` solid: put a USDZ into `ios-src` |
| What opens or moves | How it works | A button with `animation-name` and `play({repetitions: 1})`. On the iPhone only from `ios-src` |

## Dimensions and points

- After `load`, `getDimensions()` gives width (`x`), height (`y`) and depth (`z`) in meters. Write them below as text, too. The example "Show Dimensions" on model-viewer's website draws the lines.
- A point is a `button` inside the viewer with `slot="hotspot-seam"`, `data-position` and `data-normal`. Both values come from a click: `positionAndNormalFromPoint(event.clientX, event.clientY)`, or from the Model Editor. Take 3 to 5 points, each for a question that customers really ask.

## AR: who sees what

| Device | What opens | What arrives there |
| --- | --- | --- |
| Android, Chrome, with ARCore | WebXR inside the page | Everything you changed |
| Other Android | Scene Viewer, Google's app. Out of order on most phones since October 2026: it opens and closes at once | When it works: the file in `src`, loaded again, without a changed color or size |
| iPhone, iPad: Safari, Chrome, Edge, Firefox | Quick Look | Without `ios-src`, a USDZ made from the current state. No animation, and a color laid over a texture gets lost |
| Firefox on Android, Google app on the iPhone, browsers inside other apps | Mostly no button | Write there: "Open in Chrome or Safari to see it in your room" |
| Computer | No button | A QR code with this page and the choice in its address |

So set `ar-modes="webxr quick-look"` until Google has repaired Scene Viewer: no button is better than one that fails. And take one finished GLB for each look: change `src` (and `ios-src`, if there is one), and everybody sees the right thing.

- Your own button: `slot="ar-button"` with the words "View in your room". The default is only an icon.
- A button in Quick Look: `#callToAction=Add%20to%20cart&checkoutTitle=Oak%20armchair` at the very end of the address in `src` or `ios-src`. The tap arrives as the event `quick-look-button-tapped`.
- AR needs HTTPS, and inside an iframe also `allow="xr-spatial-tracking"`. The server has to send your own USDZ as `model/vnd.usdz+zip`.
- Safari 27 has a `model` element of its own, Chrome and Firefox don't. It doesn't replace this yet.

## For everybody

- `alt` says what one would see: "Oak armchair, black cushions". Arrow keys turn the model, Page Up and Page Down zoom. `a11y` takes the spoken names of the views in the shop's language.
- Buttons "Front", "Back" and "Seat" set `camera-orbit`, for people who can't drag.
- All photos stay. Not every device shows 3D.

## What to count

`load` and how long it took, the first `camera-change` with `detail.source` `user-interaction`, the click on your AR button (`ar-status` reports only WebXR), each choice, the cart. On Shopify `Shopify.analytics.publish(name, data)` hands them to the shop's pixels. Compare all visitors with and without 3D, not those who turned it with those who didn't: they wanted it more to begin with.
