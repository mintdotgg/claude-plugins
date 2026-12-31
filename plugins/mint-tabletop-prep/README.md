# Tabletop RPG Prep: NPCs, Encounters & Loot for Game Masters by Mint

"They want to talk to the blacksmith, and I don't have a blacksmith." Here is Hesk: three words at a time, wants to be asked for something beautiful, has made two keys to the treasury. And when your players open the chest, it's right there on the tablet in the middle of the table, and they turn it. No account, no API key and no payment.

In the Claude apps, open **Plugins** and search for "tabletop RPG". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Session in two hours. They've just reached the harbor."
- "I need a tavern NPC, fast."
- "An encounter on a bridge that isn't just a fight."
- "Loot for four players, and no +1 swords."
- "A one-shot for tonight, five people, two have never played."
- "Something to show them when they find the tomb."
- "Here is what happened last time: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `tabletop-prep` | Forms for people, villains, encounters, finds, places and one-shots, a ten-minute session plan (inspired by Michael E. Shea's *Return of the Lazy Dungeon Master*), notes afterward. Short enough to read while the players talk |
| `tables.md` | 24 people, 16 encounters, 20 finds with a story, 10 places, three finished small dungeons, help when the session stalls |
| `props.md` | 146 handouts by place (58 with something to find by turning them): the second door of the inn, the halo of the imp, the number on the telegraph key |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven, Quaternius and the Smithsonian; you may print them or use them in your own game.

## Good to know

- It works with every rule system (fantasy first, with space and wilderness handouts too) and copies from no rule book. If you want numbers, tell it the system, and check them in your book.
- Want Claude to be the game master? For that, get our plugin Text Adventure & RPG.
- The objects stand still, and the viewer shows their plain name.
- Don't count on Claude remembering this chat. It gives you a line or a page to keep; paste it next time.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your campaign and your players are not sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

An object that does not show what the table says? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
