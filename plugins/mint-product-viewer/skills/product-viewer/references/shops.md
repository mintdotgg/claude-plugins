# In which shop

Read on January 2, 2027. If a menu isn't there, ask for a screenshot.

## Shopify

- **The file:** **Products**, the product, **Media**, **Upload new**. GLB or USDZ, Shopify makes the other one. Up to 500 MB, but above 15 MB Shopify changes the file to shrink it, so stay below. At most 250 in a store on Basic, 1,000 on Grow, 5,000 on Advanced, videos included.
- **No model yet:** some shops have **Generate 3D model** in the Shopify app (1 to 4 photos). Set the real size under **Dimensions** and compare the back with the product.
- **Where it shows:** in Shopify's own themes (Horizon: block **Product media**, Dawn: section **Product information**) and in recent versions of most others. A tap on the picture starts the model. **View in your space** works on iPhones. On Android it opens Google's Scene Viewer, which has closed at once on most phones since October 2026: there only your own viewer helps, with WebXR (`viewer.md`). A variant can't have a 3D model as its medium.
- **The built-in viewer is model-viewer 1.12** from 2022. The filter `model_viewer_tag` takes its attributes, `variant-name` too. Later ones do nothing: `tone-mapping`, `disable-pan`, `extra-model`. `setBaseColorFactor` wants 4 linear numbers from 0 to 1 there, no color as text.
- **More than that:** your own viewer in **Product information**, **Add block**, **Custom Liquid**, with version 4.4.0 and without `data-shopify-feature`. A page can hold only one version, the first one wins. So take the 3D file out of the gallery. In **Content**, **Files** the link icon copies its address.
- **Follow the choice:** `document.addEventListener("shopify:product:select", ...)`. `event.selectedOptions` has each `name` and `value` at once, `event.promise` brings `variant` with `price.amount` later, or `null`. Product cards send it too, so compare `event.product.handle`. Horizon 4.5 and Dawn from 16 send it. In older Dawn themes listen for `change` on the field `id` of the product form, the number of the variant. If the variants in the GLB are named like the option's values, `viewer.variantName = value` does the rest. Horizon replaces its gallery with each choice, which closes an open 3D view. Your own block stays.
- **Choices:** 3 options, 2,048 variants. More choices are fields named `properties[Seat]` in the product form. They reach cart and order, but have no price, nobody checks them, and the order mail shows them only if you change its template.
- **Price:** what costs more is a variant or a product of its own, never only a field. An extra product goes into the same `cart/add.js` call, with `parent_id` set to the main variant. The customer can still remove it, so the workshop builds only what is paid. For a calculated price: one variant for each step, or a draft order with your own price as a quote. Apps can split a line into parts with fixed prices (`lineExpand`), but change its price (`lineUpdate`) only on Plus.

## WooCommerce and WordPress

- The gallery of WooCommerce 11.4 takes no 3D, and WordPress 7.2 refuses `.glb` and `.usdz`. A small plugin of your own allows them in the filter `upload_mimes` (`model/gltf-binary`, `model/vnd.usdz+zip`), only for users who may edit products. If the server reports the file as binary or zip, it still fails: then correct type and ending in `wp_check_filetype_and_ext`.
- The same plugin gives each product a field for the file's address, loads model-viewer with `wp_enqueue_script_module` on product pages only, and prints the viewer with a shortcode.
- **Where:** in a block theme **Appearance, Editor, Templates, Single Product**, block **Shortcode**. In a classic theme the action `woocommerce_after_single_product_summary`, priority 5, above the tabs.
- **Follow the choice:** the classic form sends the jQuery event `found_variation`. The block **Add to Cart + Options (Beta)** sends none: watch the attribute `value` of its hidden field `variation_id` with a `MutationObserver`.
- **Your own fields:** print them with PHP in `woocommerce_before_add_to_cart_button`. The block form doesn't send fields that a script adds.
- **Price:** keep the choice in `woocommerce_add_cart_item_data`, check it in `woocommerce_add_to_cart_validation`, calculate in `woocommerce_before_calculate_totals`. That runs more than once for a page: start each time from a fresh `wc_get_product()`, or the surcharge is added twice. Show the choice with `woocommerce_get_item_data`, write it into the order in `woocommerce_checkout_create_order_line_item`.

## Webflow

- Assets take no GLB: host it elsewhere.
- **Code Embed** needs a Site plan or a paid Workspace. Preview or publish to see it. Bind the file's address from a product field with the purple dot.
- An embed doesn't follow the variant, page elements do: show the SKU in one and watch that. 3 option sets, 50 variants.

## Wix

- The Media Manager takes `.glb` up to 25 MB, the product gallery doesn't.
- **Custom Element** (Wix Editor: **Add Elements, Embed Code**; Studio: **Add Elements, Embed & Social**): your script, a **Velo File** in `public/custom-elements` or an address, defines its own tag and puts `model-viewer` into it. Needs a Premium plan, a domain and no Wix ads. Judge it on the published site. The Harmony editor lists only **Embed code**, an iframe: test AR before you promise it.
- **Follow the choice:** page code with `onChoiceSelected` of the product page, then `setAttribute` on the element. All products share this page: look up the file by product.
- 6 options with prices, modifiers have none.

## Squarespace

- **Code** block, mode HTML. Scripts need the Core, Plus or Advanced plan. In 7.1 add a section to the product page, it stands below the product. In 7.0: **Additional Info**. If you see nothing while logged in: **Preview in Safe Mode**.
- The link editor takes a GLB up to 20 MB, but a viewer can't read it: the file server doesn't allow other pages. Host it elsewhere.
- 6 options, 250 variants.

## Plain HTML, and where files live

On the shop's own domain, or on storage where you can set `Access-Control-Allow-Origin`. HTTPS, a GLB as `model/gltf-binary`, a USDZ as `model/vnd.usdz+zip`.
