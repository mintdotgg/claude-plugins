# Room Planner: Furniture Layout & Interior Design in 3D by Mint

"My living room is 5.2 by 3.6 m, door at the bottom left, window opposite. Sofa, TV, a desk, and four people should be able to eat there." Claude gives you two or three layouts on one page: a plan to scale, the same room in 3D, and a walk through it. A check has measured before whether the door opens, the drawers pull out and every place can be reached. Drag the furniture yourself, and it measures again at once. No account, no API key and no payment.

In the Claude apps open **Plugins** and search for "room planner". If the plugin's page does not say **Connected** under **Connectors** after you have added it, press **Connect** there once. In Claude Code it stands in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Where do I put the bed? The room is 3.4 by 3.1 m." With a photo it goes faster.
- "Does a corner sofa of 2.6 m fit into my living room?"
- "Plan a home office in 11 by 10 feet, and I still want a sofa bed."
- "Kids' room for two, 12 square meters, with room to play."
- "I like dark wood and green. Show me furniture that fits."
- "Here is my layout, I have moved the desk: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `room-planner` | Asks little, plans two or three layouts that really differ, measures them before you see them |
| `page.md` | The page: plan, 3D, walk and check, with 46 kinds of furniture in any size and color |
| `distances.md` | How much room people need, room by room, and usual sizes of beds, tables and sofas |
| `pieces.md` | 60 pieces of real furniture in six styles, to look at in 3D |
| Connector `mint-free-models` | Opens a piece of furniture in 3D so that you can turn it. It searches more than 700 free models |

The furniture on the page is drawn as simple forms in its real size. The pieces in the viewer are CC0 models by Poly Haven, Kenney and Quaternius.

## Good to know

- The page loads the 3D library three.js from jsDelivr when you open the 3D view. The plan works without it.
- Measure again before you buy. The plan is as good as the numbers you give.
- It plans furniture. Which wall carries, and where pipes, gas and cables run, only a professional on site can say.

## What it sends, fetches and runs

- **Sent:** the name of a piece that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your room, your photos and your layouts are not sent there.
- **Fetched:** a 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks and no background processes. Claude can measure a layout with ten lines of code that stand in `page.md`.

A piece of furniture is missing, or the check is wrong? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
