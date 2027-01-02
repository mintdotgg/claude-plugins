# A configurator

## Should it be one?

- A choice that nobody can see (storage, warranty): a plain option is enough.
- 5 fabrics and nothing else: variants with good photos, and one 3D view.
- Every order is discussed anyway: the viewer and a form for a quote.
- Nobody will keep files and prices up to date: don't start.

Ask for the list of what goes with what. If the shop has none, write that first. It is half of the work.

## Data first

One object for each product, apart from the code:

- `groups`: id, name, kind (material, part, size) and the options, each with id, name, SKU or surcharge, and its material or file.
- `rules`: pairs of ids that don't go together, each with the sentence the customer reads: "Only with steel legs".
- `start`: a complete, allowed look, the one that sells most.

One function `apply(choice)` does everything: check the rules, change the model, show the price, write the address, fill the form. Buttons only change `choice`. So a click, a link and the back button all take the same way.

Run it again at every `load`. Before the first one `viewer.model` is missing. After each new `src`, also of an `extra-model`, the colors that the script had set are gone.

Gray out what doesn't go and say why. If a new choice rules out an old one, take the nearest allowed option and say so. Start with 3 to 5 groups and at most 8 options in view.

## Four ways to change the look

| Way | Good for | Know before |
| --- | --- | --- |
| Variants in one GLB (`KHR_materials_variants`) | 2 to 12 finished looks, one for each SKU. `availableVariants` lists them, `variantName` sets one, `null` is the original | A flat list: 4 fabrics and 3 woods make 12. All textures are in the file. A wrong name changes nothing and gives no error |
| Color of a material | One shape, many colors: `viewer.model.getMaterialByName("cushion")`, then `pbrMetallicRoughness.setBaseColorFactor("#7a2e1f")` | The color multiplies with the texture, and black stays black. Take the texture away first: `pbrMetallicRoughness.baseColorTexture.setTexture(null)`, or give the file a light gray one |
| Another texture | Fabrics and woods: `await viewer.createTexture(address)`, then `baseColorTexture.setTexture(texture)` | 1024 pixels, and the same scale for all. Load the next ones ahead |
| Another part | `extra-model` inside the viewer with `src`, `offset`, `orientation`, `scale` (from 4.3) | All parts share one zero point. Its materials are in `part.model`, `variantName` reaches only the main file. Scene Viewer on Android shows only the main file |

- A new `src`, even of one part, empties the whole viewer until the file is there. So load it first, `await (await fetch(address)).blob()`, then set `src`.
- model-viewer has no switch that hides a part. Made transparent, it still casts its shadow. So parts that come and go are files of their own.
- Materials that aren't in use load late: `await material.ensureLoaded()` before you change one.

## Try it today

`modern-oak-armchair` from `models.md` has the materials `modern_arm_chair_01_pillow` and `modern_arm_chair_01_legs`. Its cushion is black leather, so take the texture away first, then set the color. The folds stay visible, they sit in other textures. `modern-wood-coffee-table` has a base and a wood in the same way.

## Price

The page shows the price, the shop decides it. Take it from the chosen variant, or send ids and sizes and let the server calculate from its own list. Never take a price, a discount or a total from the page: anybody can change it there. The server checks the rules and sizes again, too, because a form can be sent without your buttons. What each shop can do is in `shops.md`.

Show the price beside every choice, not only at the end. Before it goes live, change a hidden field in the browser's tools and order: the cart has to show the right price or refuse.

## A link that keeps the choice

`?seat=rust&legs=oak`: write it with `URLSearchParams` and `history.replaceState`, read it at the start, and check it with the same rules. Use ids, names get translated. Leave the shop's own parameters alone (`variant` on Shopify). The same link goes into the QR code for the phone, into the order, and to the partner who has to agree.

## With the order

Each choice in words and as id, sizes with their unit, the link, the date of the price list. Then place a test order and read it as the workshop: is everything there, also in the mail?

## Made to measure

- A field has a smallest and a largest value and a step. The page checks it, the server checks it again.
- Stretch only what may get longer: the table top as an `extra-model` with `scale`, while the legs move with `offset`. A scaled leg gets thick, and a texture gets coarse. Beyond about 20 percent use several lengths.
- Then, in this order: `await part.updateComplete`, `getDimensions()` to see whether the size is right, `updateFraming()`.
- Price in steps: round up to the next 10 cm and look it up in a table of width and depth.
- Say what the picture shows: "Picture: 180 cm".

## When three.js

When shapes come from numbers, when parts snap to each other, or when more than about 10 parts load one by one. Then: `GLTFLoader` (variants only with an extra plugin), `OrbitControls`, light from `RoomEnvironment` through `PMREMGenerator`, `toneMapping` set to `NeutralToneMapping` (the default is none), and `material.clone()` before you change one. Draw only when something changes. `apply(choice)` stays as it is. AR needs a finished file then: `USDZExporter` makes one for the iPhone in the browser, Scene Viewer wants a GLB at a public address.
