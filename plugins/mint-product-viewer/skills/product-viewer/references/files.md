# The file

## What a product model needs

- **GLB** for the page. A USDZ only if the iPhone should get something special: Shopify and model-viewer make one themselves.
- **Real size:** 1 unit is 1 meter, the height points to +Y, the front to +Z.
- **Zero point:** in the middle under the product, on the floor. For a ceiling lamp in the middle on top.
- **A material of its own** for everything that changes by itself, named after what the customer chooses: `cushion`, `legs`, not `Material.003`. Only letters, digits, `_` and `-`.
- **Nothing left over:** no cameras, lights or forgotten parts. One small leftover far below makes the whole product float in the room.

## How big it may be

| Where | Size | Triangles | Draw calls | Textures |
| --- | --- | --- | --- | --- |
| One product on a phone (Khronos) | 3 MB | 150,000 | under 20 | 2048 |
| One of many in a planner (Khronos) | 1 MB | 40,000 | under 5 | 1024 |
| Quick Look on the iPhone (Apple) | | under 100,000 | about 50 meshes | 1024, at most 2048, 6 in all |
| Scene Viewer on Android (Google) | 10 MB | 30,000 to 50,000, at most 100,000 | 10 materials | at most 2048, only JPEG and PNG |
| Shopify | about 4 MB | | | |
| Google's product listings | 10 MB, at most 15 | | | |

A draw call is one mesh with one material. Aim at 2 MB, then the model is there before the customer scrolls on. Google shows 3D only for shoes and home goods, in a few countries. It reads the file from `virtual_model_link` in Merchant Center, or from the product's structured data: `subjectOf`, type `3DModel`, with `encoding` and `contentUrl`.

## Make it small, in this order

1. **Textures** first, they are most of the weight. 1024 pixels, 2048 only for what fills the picture. JPEG, and PNG only for what is transparent. WebP is smaller, but Google names only JPEG and PNG for Scene Viewer: with WebP the product can be missing in the room. A texture of 2048 takes at least 16 MB in the phone's memory, whatever the file weighs.
2. **Triangles:** files from CAD often have millions. Reduce them and bake fine detail into a normal map.
3. **Join** what has the same material.
4. **Compression** last, and not for a file that goes to Shopify: with Draco, making the USDZ can fail. On other sites Draco works in model-viewer right away. Its decoder comes from a Google server and weighs over 100 KB, so it has to save more than that. Meshopt is off there until you set `meshoptDecoderLocation`. KTX2 saves memory, hardly any download, and in 4.4.0 it breaks the automatic file for the iPhone.

## Out of Blender

**File, Export, glTF 2.0**, format **glTF Binary**, with **+Y Up** and **Apply Modifiers**, and under **Data, Material** the images as JPEG. Apply the scale first (**Ctrl A, Scale**), or sizes come out wrong.

Looks for one shape: switch on the variants' UI in the preferences of the glTF add-on, then use the tab **glTF Variants** in the 3D View. Give every part its material in every look and press **Assign to Variant**, also for parts that stay the same, or they keep the material of the look before. Name the variants like the shop's options. **Assign as Original** sets the one that shows without a choice.

## Where the model comes from

- **From the maker:** ask for the CAD file first. It has the true shape and size, and needs reducing.
- **From an artist:** 6 photos (front, back, left, right, top, bottom), close-ups of the material, sizes in millimeters with a sketch.
- **From a scan:** good for matte, patterned, stiff things larger than 8 cm. Glass, chrome, smooth single colors and thin parts fail.
- **Made from photos by software:** fast, but size and back are guesses. Set the real size and hold it against the product before a customer sees it.

Photos alone don't turn. If only the front matters, good photos are the better buy.

## What to order from an artist

"One GLB, at most 3 MB and 100,000 triangles, no compression. 1 unit is 1 meter, size 82 x 102 x 99 cm, zero point in the middle on the floor, front to +Z. Textures JPEG 1024, the wood 2048. Materials `cushion` and `legs`. 3 variants, named like our SKUs. Plus the source file, and the right to use the model in our shop, in ads and on marketplaces."

## Check it in 5 minutes

1. The Khronos glTF Validator, a web page that keeps the file on the computer: no errors.
2. Once around and from below: no holes, no black patches.
3. `getDimensions()` against a tape measure.
4. A photo in daylight beside it: is the color right?
5. One iPhone and one Android phone: does it stand on the floor in its real size?

In Claude Code you can read much of this yourself: a GLB begins with a JSON part that lists materials, variants, textures and extensions, and the smallest and largest values of each mesh, times the scale of its node, give its size.
