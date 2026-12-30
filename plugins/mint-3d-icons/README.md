# 3D Icons & Clip Art: Free PNG Pictures by Mint

"Build a page for my booking app." The cards show a calendar, a chat bubble and a shield in 3D instead of emojis and gray boxes, all in one style and with a clear background. No account, no API key and no payment.

In the Claude apps open **Plugins** and search for "3d icons". If the plugin's page does not say **Connected** under **Connectors** after you have added it, press **Connect** there once. In Claude Code it stands in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Replace the emojis on this page with real icons."
- "Six slides about our solar system, with pictures."
- "Flash cards with farm animals for my daughter."
- "A menu for a burger place, one picture for each dish."
- "I need clip art for a birthday invitation, pirates."
- "Icons for chart, calendar, chat and security, all in one style."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `icons-and-clip-art` | Picks one look for the whole design, finds a picture for each word, copies the files into your project and sizes them |
| `pictures.md` | The names of 1,363 pictures by theme: 96 soft clay icons for business, chat, media and emoji faces, and 1,267 low-poly things from food and furniture to space and holidays |
| Connector `mint-free-models` | Finds what the lists do not have, from hand tools to dinosaur bones, and opens an object in 3D so that you can turn it |

Each picture comes as a PNG of up to 524 pixels, cut to the edge, and as a square WebP of 1024 pixels (the clay icons 512).

## Good to know

- They are pictures of small 3D objects, not line icons. For arrows, menus and checkmarks take a line icon set.
- There are three looks: 96 clay icons, about 1,500 low-poly things and about 400 realistic ones. One design should keep to one of them.
- Shapes are simple. For photographs or a drawing in your own style take something else.
- No logos, brands or real persons.

## License

The pictures are CC0: use them for commercial work, change them and give them away; no credit is needed. The clay icons are by Mint. The things were drawn from CC0 models by Kenney, Quaternius, Kay Lousberg, Poly Haven and the Smithsonian. The plugin's own files are under the MIT license.

## What it sends, fetches and runs

- **Sent:** the words that Claude searches for go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your text and your files are not sent there.
- **Fetched:** the pictures, from `https://mint.gg` or `https://raw.githubusercontent.com`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something missing, or a picture that does not show what its name says? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
