# When something does not work

Ask for the phone, the browser and the first red line in the console. Faults in AR never show on a computer.

| What they see | Why | What to change |
| --- | --- | --- |
| Only the poster, and "blocked by CORS policy" | The file lies on a server that doesn't allow other pages: uploads at Squarespace, files on mint.gg, shared links of cloud drives | Onto the shop's own domain, or a host with `Access-Control-Allow-Origin` |
| Nothing loads, and the address begins with `file:` | The page was opened with a double click | Open it through a web server, on your own computer too |
| Nothing and no error, or a tiny viewer | No height: `height: 100%` in a parent without one is 0, no CSS at all gives 300 by 150 pixels | `display: block`, `width: 100%` and `height: min(100vw, 560px)` on the viewer itself |
| A syntax error that names `export` | The script isn't loaded as a module | `type="module"` |
| "the name "model-viewer" has already been used with this registry" | The theme or an app loads a second version | Keep one. On Shopify see `shops.md` |
| An attribute does nothing | The version is older than the description (Shopify's is 1.12). For the camera: the limits win | Look at the version, then take your own viewer. Widen `min-camera-orbit` and `max-camera-orbit` |
| "Cannot read properties of undefined (reading 'getMaterialByName')" | The script ran before the model was there | Do it in `load`, and again after each new `src`, which takes the colors away |
| A variant changes nothing, no error | The name isn't exactly the one in the file | Compare with `availableVariants` after `load`. Capitals and spaces count |
| The color buttons do nothing, or it only gets darker | The color multiplies with a dark texture | `baseColorTexture.setTexture(null)` first, or a light gray texture |
| One part keeps the old color | It has no material for this variant | Assign all parts in every variant |
| Black, or much too dark | The occlusion texture has an empty red channel. Or the file says nothing about metal, then everything counts as metal | To test: `material.occlusionTexture.setTexture(null)`. In the file: red channel white, `metallicFactor` 0 for wood and fabric |
| White, though the file has textures | An old kind of material (`KHR_materials_pbrSpecularGlossiness`), gone since version 3 | Open it in the Model Editor, which converts it, and save it again |
| Tiny in the viewer, or it floats in the room | A leftover far from the product | `getDimensions()` shows it: bigger than the product. Delete it in the file |
| "Sorry, you are not allowed to upload this file type" | WordPress doesn't know GLB | The two filters in `shops.md` |
| Shopify: "Failed to convert model to USDZ format" | Mostly Draco compression | Export without compression |
| "setMeshoptDecoder must be called" | Meshopt compression, which is off in model-viewer | Export without it, or set `meshoptDecoderLocation` before the library loads |
| No AR button | A computer, no HTTPS, an iframe without `xr-spatial-tracking`, Firefox on Android, or a browser inside another app | Test in Safari and in Chrome on the phone itself |
| Android: AR opens and closes at once | Google's Scene Viewer, out of order on most phones since October 2026. Google is working on it, so look up whether it is back | Your own viewer with `ar-modes="webxr quick-look"`, opened in Chrome. Shopify's built-in button can't do that |
| iPhone: a tap on AR does nothing | KTX2 textures, a fault in model-viewer 4.4.0. It was repaired in December 2026 for the version after it. With a USDZ of your own: the server sends the wrong type | JPEG textures, or a USDZ in `ios-src`. Type `model/vnd.usdz+zip` |
| iPhone: glass is solid in the room | The automatic USDZ doesn't know `KHR_materials_transmission` | A USDZ of its own in `ios-src`, or glass as plain transparency (alpha blend) |
| Android: the wrong color or a missing part in the room | Scene Viewer loads the file in `src` again | One finished GLB for each look, and change `src` |
| Android: the camera opens, but no product | WebP or KTX2 textures, or an address that isn't public | JPEG textures, no login in front of the file |
| Huge or tiny in the room | Built in millimeters or centimeters | Scale it in the file. `scale` in the page doesn't reach Scene Viewer |
| Colors unlike the photo | An environment picture, another `tone-mapping`, or a photo with warm light | Both back to the default, and a photo in daylight |
| The page got slow | The viewer loads at once, several viewers, or textures of 4096 | Load it with a tap (`viewer.md`), one viewer that changes its `src`, 1024 |
| Shopify: the 3D view closes when a color is chosen | Horizon builds its gallery again | Your own viewer in a block **Custom Liquid** |
| WooCommerce: the model ignores the choice | The newer product form sends no event | Watch `variation_id`, see `shops.md` |
| WooCommerce: the surcharge counts twice | The calculation runs more than once and adds to the current price | Start from a fresh `wc_get_product()`, see `shops.md` |
| The order doesn't say what was chosen | The fields stand outside the product form, a script added them to WooCommerce's newer form, or the customer used a quick-add button | Into the form, on WooCommerce with PHP, and no quick-add for this product |

Change one thing, then look again. If it still fails, test with a model from `models.md`: if that one works, the fault is in the file, not in the page.
