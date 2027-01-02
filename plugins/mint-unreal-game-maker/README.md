# Unreal Engine 5 Game Maker: Blueprints, C++ & Levels by Mint

"Night shift in an old house, and somebody else is in there. Tonight, please." Claude says what the first version is, a corridor, three rooms, a flashlight, a key, and what can wait. Then you build it in Unreal Engine 5 together: which template to start from, each Blueprint node with its pins and where every wire goes, or the C++ class with its Blueprint child, and what you should see after Play. No account with us and no payment. Unreal Engine itself is free to start with, from Epic Games.

In the Claude apps, open **Plugins** and search for "Unreal". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "I opened Unreal for the first time. What can I finish tonight?"
- "A door that opens with a key, in Blueprint. Every node, please."
- "Blueprint or C++, if I want twelve kinds of towers?"
- "Accessed None, and my door stays shut. What's wrong?"
- "It runs at 15 frames a second on my laptop."
- "Put barrels, shelves and a car where my gray boxes are."
- "Here is my line from yesterday: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `unreal-game-maker` | Plans the smallest version that is fun and builds it with you, one step at a time |
| `games.md` | Eight kinds of games: template, parts, numbers, what comes first |
| `project.md` | Input, C++, models, light, speed, packaging and teams as they are in Unreal 5.9 |
| `graphs.md` | Blueprint graphs written out: door, use, health, enemy, waves, menu, saving |
| `fixes.md` | Twenty faults: what you see, why, what to change |
| `models.md` | Free 3D models by theme, with their heights |
| Connector `mint-free-models` | Searches more than 700 free CC0 models and opens them in 3D |

## Good to know

- It knows Unreal 5.9 best and looks at your version first. With an older one say which it is.
- Blueprints, levels and materials can't be written as text. Claude describes them so that you can build them, and writes C++, data tables and scripts for the editor. In the other direction it's easy: copy the nodes of a graph in Unreal, paste them into the chat, and Claude can read them.
- In Claude Code it works in your project's files. In a chat you paste.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.
- Made by Mint. Unreal Engine is a trademark of Epic Games, which has nothing to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the words Claude searches for and the name of a model that it opens go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your project and your code are not sent there.
- **Fetched:** 3D models and their pictures, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
