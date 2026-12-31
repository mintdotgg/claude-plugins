# Learn Blender: 3D Modeling Lessons & Daily Practice by Mint

"What should I model today?" A barrel opens in the chat. You turn it, see a cylinder with a belly and three hoops, and model it: Ctrl R, S, Shift D, P, Solidify. Then you send a screenshot, and Claude tells you what works, the one thing to change first, and how to see it for yourself. No account, no API key and no payment. Blender itself is free, too, from blender.org.

In the Claude apps, open **Plugins** and search for "learn Blender". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "I want to learn Blender. Where do I start?"
- "Give me something to model for tonight."
- "How do I model a sword?"
- "What do you think of this?" with a screenshot
- "Why is my bevel wider on one side?"
- "Low-poly things for my first game, please."
- "A Blender lesson of 45 minutes for my class of 14-year-olds."
- "Here is my line from yesterday: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `blender-lessons` | One object at a time: look, the way with its keys, your screenshot, one repair. A line to keep for next time |
| `course.md` | Thirty objects in four weeks, from a table to a scene with light: real sizes, what is new in each, what to compare. Lists by wish, from swords to food |
| `fixes.md` | Thirty things that go wrong: what you see, why, what to press |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven, Quaternius and the Smithsonian. You can also download them and open them in Blender beside your own.

## Good to know

- Claude sees a screenshot, not your file. A picture of the whole window, with Wireframe on, makes the answer much better.
- Keys and names are those of Blender since version 4. Tell it your version if something is not where it says.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.
- Made by Mint. Blender is a trademark of the Blender Foundation, which has nothing to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your screenshots and your words are not sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

A step that does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
