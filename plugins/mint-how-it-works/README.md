# How Things Work: Machines, Inventions & Science in 3D by Mint

"How did they send a message through a wire in 1844?" A telegraph key from that very year opens in the chat. You turn it, find the lever and its contact, and suddenly it's simple: a switch, a long wire, and a magnet at the other end. No account, no API key and no payment.

In the Claude apps, open **Plugins** and search for "how things work". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "How does a microwave oven work?"
- "Show me a machine I've never seen."
- "Why does a pendulum clock need such a tall case?"
- "Explain electricity to my son, he's 9."
- "Something with magnets that we can try this afternoon."
- "A physics lesson about levers, 45 minutes, sixth grade."
- "Go through the electric century with me, one invention a day."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `how-it-works` | One idea in one sentence, the way from cause to effect, a wrong belief, something to try. As deep as you ask |
| `machines.md` | More than fifty things, from the kettle to the rocket plane: what you can find by turning them, what people wrongly think, one for each day of the month |
| `ideas.md` | Ten ideas behind nearly everything, series, a lesson, rules for experiments at home |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

Among them are scans of originals in the Smithsonian: the Morse and Vail telegraph key of 1844, Thomas Davenport's electric motor of 1837, Joseph Henry's battery of 1832, the Bell X-1. The other objects are CC0 models by Kenney, Poly Haven and Quaternius.

## Good to know

- The objects show the outside. The inside is explained, and drawn if your app can show drawings.
- Experiments use batteries and things from the kitchen, never the wall socket. Old televisions and microwave ovens stay closed, also when they are unplugged.
- Claude can be wrong about a detail. Where it isn't sure it should say so; ask it.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your questions are not sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

An explanation that is wrong? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
