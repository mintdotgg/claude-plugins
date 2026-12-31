# Crafts for Kids: Clay, Cardboard & Paper Projects in 3D by Mint

"It's raining, we have a shoe box, and she's five." A treasure chest opens in the chat, she turns it and finds the round lid and the two handles, and then you build one together. Four to seven steps, the one trick that matters, and a game to play with it afterward. No account, no API key and no payment.

In the Claude apps, open **Plugins** and search for "crafts for kids". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "It's raining. What can we make out of a cardboard box?"
- "My son is 4 and wants to make a pig from clay."
- "A knight's costume by tomorrow, please."
- "A craft for a birthday party with eight children, 40 minutes."
- "A dinosaur week for my kindergarten group."
- "We only have paper, scissors and glue."
- "Here is our craft line: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `kids-crafts` | Look, build, play: what to ask the child, steps that are movements, what the grown-up does, what to do when it falls apart |
| `projects.md` | 38 projects from clay, cardboard, paper, leftovers and dough, each with the object to look at, age, time, material and its trick, and six themes for a week |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven, Quaternius and the Smithsonian.

## Good to know

- Ages mean: with a grown-up beside the child. Cutting thick cardboard, hot glue, needles and the oven are for the grown-up. Nothing small for children under three.
- The model is for looking, not for copying. A pig with five legs is a good pig.
- Please leave out names and photos of children. A photo of the finished thing is enough.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it next time, and you go on from there.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Nothing about you or the child is sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

A step that does not work? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
