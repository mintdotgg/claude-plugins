# Learn to Draw: Drawing Practice from 3D Objects by Mint

"Give me a drawing exercise." A flower pot stands in the chat, you turn it until you look into it a little from above, and draw it: middle line, two ellipses, two sides. Then you send a photo of your sheet, and Claude tells you what works, the one thing to change first, and how you can see it for yourself. No account, no API key and no payment.

In the Claude apps open **Plugins** and search for "learn to draw". If the plugin's page does not say **Connected** under **Connectors** after you have added it, press **Connect** there once. In Claude Code it stands in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "I want to learn to draw. Where do I begin?"
- "Ten minutes of drawing practice, please."
- "I never get perspective right. Help me."
- "What do you think of this sketch?" with a photo of it
- "Give me an idea for today's sketch."
- "My daughter is 6 and wants to draw a dragon."
- "An art lesson of 45 minutes for eleven-year-olds, please."
- "Here is my line from yesterday: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `drawing-coach` | One exercise at a time, an honest look at your drawing, measures that you can take yourself, exercises for five minutes, drawing with a child, a lesson for a class, a line to keep for next time |
| `course.md` | 30 exercises in four weeks: seeing and line, boxes and space, light and surface, animals, heads and hands. Each with its object, the view and the usual mistake. Lists by wish, from cats to steam engines |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven, Quaternius and the Smithsonian. What you draw from them is yours.

## Good to know

- Claude sees a photo of your sheet, not your sheet, and not what you see on your screen. A screenshot of the view beside the photo makes the answer much better.
- It can be wrong about a small proportion. That is why it always says how you can check it.
- Claude forgets a chat when it ends. At the end it gives you a line; paste it next time.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your drawings and your words are not sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

An exercise that does not work? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
