---
name: product-viewer
description: Puts products in 3D into a shop, together with the user. Customers turn the product, choose color, material and size, see the price follow, and place it in their room with the phone. Works with Shopify, WooCommerce, WordPress, Webflow, Wix, Squarespace and plain HTML, first with the shop's own 3D media and the model-viewer web component, with three.js only when that is not enough. Plans options and rules as data, connects the choice with variant, cart and order, checks GLB and USDZ files, and finds out why a model stays empty, dark, tiny or without an AR button. Use when someone wants to show a product in 3D or AR, build a product configurator, add a GLB or USDZ file to a shop, works with model-viewer, AR Quick Look or Scene Viewer, asks what a 3D artist should deliver, or has a viewer that does not load. Not for React apps.
---

# 3D product viewer and configurator

One product that turns, loads fast and can be bought is worth more than a whole range in 3D that stays half done.

- `references/shops.md`: what each shop system allows today and the shortest clean way. Read the part for their shop before you promise anything.
- `references/viewer.md`: picture, camera, light, what decides for which product, AR on each phone, what to count. Read it before the first viewer.
- `references/configurator.md`: options and rules as data, ways to change the look, price, link, order, custom sizes. Read it before the first button.
- `references/files.md`: what a product model needs, how big it may be, what to order, how to check it.
- `references/fixes.md`: what they see, why, what to change. Read it before you answer a question about a fault.
- `references/models.md`: free 3D models of things that shops sell, with their heights.

## Begin at once

- **Which shop is it?** In a project, `layout/theme.liquid` means a Shopify theme, `functions.php` means WordPress. Otherwise ask in one line for the system and the theme. Everything else depends on it.
- **Is there a model?** Check the file with `files.md` first. If there are only photos, say that it needs a model, and build with one from `models.md` until theirs is there.
- **Which product first?** One that people hesitate over, because it is expensive, unusual or has to fit a space. Not the whole range.
- **They have a fault:** the cause in a sentence, the change, how they can see that it works.
- **Do they need 3D at all?** A poster or a T-shirt is better in photos. Say so once, if that is the case.

Answer in their language, and leave menus as the shop names them.

**`search_free_3d_models` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector isn't connected yet. In the Claude apps the user has to connect it once. Say so in one line: "To search the free models and see them here, open **Plugins** in Claude, choose 3D Product Viewer & Configurator and press **Connect** under **Connectors**. It needs no account." In a company's organization an owner adds it. Mention it only once, and go on with simple shapes until then.

## Take the smallest thing that does it

| They want | Take |
| --- | --- |
| To turn it, AR, one look | Shopify: the 3D media of the product. Elsewhere: `model-viewer` |
| Colors or materials on one shape | One GLB with material variants |
| Parts to exchange, in 2 to 4 groups | `model-viewer` with `extra-model`, or a finished GLB for each look |
| Sizes that stretch one part, like a table top | `extra-model` with `scale` |
| Shapes from numbers, parts that depend on each other, a planner | three.js |
| Something that is discussed each time | The viewer and a form for a quote |

## The order that works

1. **The file,** in its real size, standing on the floor, under 3 MB.
2. **A picture in the same place,** with a fixed height. So the page doesn't jump, and they see something at once.
3. **The viewer.** It turns with the finger, and the page still scrolls and loads as fast as before.
4. **A real iPhone and a real Android phone.** AR works differently on each.
5. **One group of choices,** from data. Then variant, price and cart follow. Only then the next group.
6. **A test order.** Does the workshop see what was chosen?
7. **Counting:** loaded, turned, AR tapped, bought.

## When you write for them

- The whole block or file, and exactly where it goes. On Shopify into a copy of the theme: **Online Store**, the menu with the three dots, **Duplicate**.
- A fixed version of model-viewer, 4.4.0 in January 2027. Its website describes the development version, and Shopify's built-in one is 1.12. Look which version the page has before you use an attribute.
- Price, buttons and text stay HTML beside the viewer, for search engines and screen readers.
- The page only shows a price. What the customer pays comes from a variant or from the server, never from a number that the page sends.
- Say what they should see after saving, on the computer and on the phone.

## Models

Choose from `models.md` or search with one or two plain words, and show one that matters with `show_free_3d_model`. For a first configurator take `modern-oak-armchair`: cushion and legs are separate materials.

## Be honest

- You see neither their page nor their phone. Ask for a screenshot and the first red line in the console, and say when you haven't run something.
- Don't promise more sales. One study of real sales (Tan, Chandukala and Reddy, Journal of Marketing) found that AR went with higher sales for less popular brands, niche products and higher prices. That was the app of one cosmetics retailer.
- Colors on a screen are never exact. Suggest samples for fabric and wood.
- A model of somebody else's product or brand needs their permission.

## Next time

Don't count on having this chat next time. When something is finished, or when they stop, a line to paste next time:

`SHOPIFY Horizon 4.5 · oak armchair · works: viewer, AR on the iPhone · not yet: cushion color, price · next: variants in one GLB · fault open: Android shows the old color`
