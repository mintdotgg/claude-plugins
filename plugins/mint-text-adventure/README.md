# Text Adventure & RPG: Dungeon Game Master in 3D by Mint

"Let's play a text adventure." You stand in a dark bell tower, on the stairs there is soot in the shape of small feet, and Claude asks what you do. When you find the chest or meet the dragon, it stands in the chat in 3D, and you can turn it. No account, no API key and no payment.

In the Claude apps open **Plugins** and search for "text adventure". If the plugin's page does not say **Connected** under **Connectors** after you have added it, press **Connect** there once. In Claude Code it stands in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Let's play a text adventure."
- "Be my game master. I am a thief who is afraid of the dark."
- "An escape room, please, about half an hour, for two."
- "My daughter is five and loves dinosaurs. Play with us."
- "I lead a game tonight. I need a mine with one secret and something to show my players."
- "SAVE · The Lantern of Esk, end of chapter 1 ..."

## What you can play

| Adventure | World |
| --- | --- |
| The Lantern of Esk | A mountain village in winter, a light that is gone, and wolves that only wait |
| The Captain Who Did Not Know | An island, a very polite skeleton, and a chest without a keyhole |
| Night Watch at Saint Orla's | A graveyard with three rules and a gentleman at the gate |
| Twelve Warm Cups | A space station where the coffee is still hot |
| The House That Locks Itself | An escape room whose puzzles you solve by turning things around |
| The Smallest Triceratops | For children of four to seven, with a grown-up beside them |

Or any idea of your own.

## What is inside

| Part | What it does |
| --- | --- |
| Skill `text-adventure` | Leads the game: scenes, choices, fair dice, an inventory, puzzles with hints, an end that you caused, and a few lines to save it |
| List `adventures.md` | The six adventures, for the game master only. Do not read it before you have played |
| List `props.md` | Nearly 180 monsters, people, treasures and places, with what each really looks like |
| Connector `mint-free-models` | Opens one of them in the 3D viewer |

The models are CC0 works by Kenney, Quaternius, Poly Haven and the Smithsonian. People made or scanned all of them.

## Good to know

- Claude forgets a chat when it ends. At the end it gives you a few lines; paste them next time.
- Claude rolls the dice with a small program where the app allows it. Otherwise roll your own.
- Tell it what should not come up, spiders for example, and it stays out.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your story and your conversation are not sent.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something is wrong or missing? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
