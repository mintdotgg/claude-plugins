# Bedtime Stories for Kids in 3D by Mint

"Emma, 4, loves diggers." A minute later Emma is the hero of a story, a small green tractor that is afraid of the dark stands in the chat, and she can turn it. You read aloud, she decides what the tractor is called, and at the end everybody yawns. No account, no API key and no payment.

In the Claude apps open **Plugins** and search for "bedtime stories". If the plugin's page does not say **Connected** under **Connectors** after you have added it, press **Connect** there once. In Claude Code it stands in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "A bedtime story for Emma, 4. She loves diggers."
- "Five minutes, please, we are late. Two boys, 3 and 6."
- "Eine Gutenachtgeschichte mit einem Fuchs."
- "He starts school tomorrow and is a little scared. Is there a story for that?"
- "Let my daughter make up the story with you."
- "Tomorrow: Emma (4), the fox Finn and the lantern ..."

## How it goes

A story has four parts. In the first three Claude shows one thing each, and there is a small question with no wrong answer. The last part has neither: it only gets slower and quieter. Read it first yourself, then put the phone away.

For two-year-olds the parts are a few lines long, for ten-year-olds there is a riddle in it. At the end you get one line to keep; paste it tomorrow, and the story goes on.

## What is inside

| Part | What it does |
| --- | --- |
| Skill `bedtime-stories` | Tells by age, lets the child in, keeps out what would keep it awake, and finds the way home |
| List `story-things.md` | More than 100 gentle animals, vehicles, trees and things of the house, and twelve seeds for stories |
| Connector `mint-free-models` | Opens one of them in the 3D viewer |

The models are CC0 works by Kenney, Quaternius and Poly Haven. People made all of them.

## Good to know

- It is made for grown-ups who read to children, not for children alone with a chat.
- A nickname is enough. Claude does not need your child's real name.
- Claude forgets a chat when it ends. Paste the line from last night.
- Claude writes, it does not read aloud. The voices are yours.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your story, names and your conversation are not sent.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something is wrong or missing? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
