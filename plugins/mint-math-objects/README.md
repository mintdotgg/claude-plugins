# Math Tutor: Geometry, Fractions & Word Problems in 3D by Mint

"How many ping-pong balls fit into this barrel?" The barrel is right there in the chat, 64 centimeters across and 93 high (or in inches, if you like). You turn it, guess, and then work it out. If you get stuck, you get a question, not the answer. No account, no API key and no payment.

In the Claude apps, open **Plugins** and search for "math tutor". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Help me with my homework", with a photo of it
- "I never understand volume and surface area."
- "A word problem for my daughter, fourth grade."
- "Five problems before my geometry test tomorrow."
- "A math lesson about circles, 45 minutes, seventh grade."
- "A puzzle with numbers, please."
- "I'm bad at math."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `math-with-objects` | See, guess, calculate, compare. Hints one at a time, and what a wrong answer means |
| `problems.md` | 27 problems for grades 2 to 10 with real sizes: chocolate, clock, tire, ladder, cardboard box, oil drum, Kepler's barrel, soccer ball, bullet train, grains of rice. Each with the way and the mistake that most people make. All answers were worked out by a program |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven and Quaternius.

## Good to know

- It does your homework with you, not for you. If you want the whole solution, ask for it plainly.
- Claude can miscalculate. It is told to check itself; if a number looks odd, say so.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your homework and your answers are not sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

A problem with a wrong answer? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
