# 3D Product Viewer & Configurator: Shopify, WooCommerce & Any Shop by Mint

"Our oak armchair in 3D on the product page, with 3 colors for the seat." Claude asks which shop it is, checks the file, and builds it with you: a picture that is there at once, a chair that turns with the finger, the colors, the price that follows, and the chair in the customer's room through the phone. If you have no model yet, you start with a free one. No account with us and no payment.

In the Claude apps, open **Plugins** and search for "product viewer". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Put our chair in 3D on the product page. We're on Shopify."
- "A configurator: 4 fabrics, 2 kinds of legs, a price that changes, and a link I can send."
- "WordPress doesn't let me upload the GLB."
- "On the iPhone the AR button does nothing. What's wrong?"
- "What exactly do I order from a 3D artist, and how big may the file be?"
- "We make tables to measure. How does the price follow the size?"

## What is inside

| Part | What it does |
| --- | --- |
| Skill `product-viewer` | Finds the shortest way for your shop and builds it with you, one step at a time |
| `shops.md` | Shopify, WooCommerce, WordPress, Webflow, Wix, Squarespace and plain HTML: what each allows today |
| `viewer.md` | Picture, camera, light, what decides for which product, AR on iPhone and Android, what to count |
| `configurator.md` | Options, rules, price, a link that keeps the choice, the order, custom sizes |
| `files.md` | What a product model needs, how big it may be, what to order and how to check it |
| `fixes.md` | 28 faults: what you see, why, what to change |
| `models.md` | Free 3D models of furniture, lamps, cameras, kitchen things and toys, with their heights |
| Connector `mint-free-models` | Searches more than 700 free CC0 models and opens them in 3D |

## Good to know

- It works best in Claude Code, where Claude sees your theme or your plugin. In a chat you get whole blocks to paste.
- Claude sees neither your shop nor your phone. Try AR on a real iPhone and a real Android phone.
- The limits and menus come from the makers' own documentation and source code, read on January 2, 2027. If a menu looks different, say so.
- It doesn't turn photos into a model, and it doesn't promise more sales.
- For React apps there is *React Three Fiber: 3D Product Viewers, Heroes & Scenes for React by Mint*.
- Made by Mint. Shopify, WooCommerce, WordPress, Webflow, Wix and Squarespace are trademarks of their owners, who have nothing to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the words Claude searches for and the name of a model that it opens go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your project and your code are not sent there.
- **Fetched:** 3D models and their pictures, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
