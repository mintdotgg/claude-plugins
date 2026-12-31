# Preschool Learning Games: Letters, Counting & Speech in 3D by Mint

"It's orange, it has a bushy tail, and it lives in the forest. Who is it?" The child guesses, and then the fox appears in the chat, ready to be turned. Claude plays with children from 2 to 7, one object and one question at a time, and tells the grown-up beside them what to say. No account, no API key and no payment.

In the Claude apps, open **Plugins** and search for "preschool". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "My daughter is 4 and bored. Ten minutes, please."
- "How do I teach my son his letters? He's 5."
- "Counting games for a three-year-old who loves dinosaurs."
- "Words with k at the beginning, for a child who says *tat* for *cat*."
- "A circle time about the farm, fifteen minutes, twelve children."
- "A week of kindergarten homeschooling, half an hour a day."
- "Here is our play line: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `preschool-games` | One riddle, one object, one question. What to say to the child, how to answer a mistake, when to stop |
| `games.md` | Twenty games by age, things we have counted ourselves, colors, rhymes, a week, circle time |
| `words.md` | 195 everyday words with their objects, from A to Z and by group |
| `speech-sounds.md` | Words for every English sound at the beginning, in the middle and at the end, pairs such as *rock* and *sock*, the steps from hearing a sound to using it, and when somebody should listen to the child |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven, Quaternius and the Smithsonian. The word lists by sound follow the CMU Pronouncing Dictionary, the ages for sounds Crowe and McLeod (2020).

## Good to know

- It is made for a grown-up with a child beside them, not for a child alone. Children under two do not need it.
- It gives practice for speech sounds, not an examination: it cannot hear your child. If you worry, let a pediatrician or a speech-language pathologist listen; early is easier than late.
- Please leave out names and photos of children. Nothing here needs them.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Nothing about you or the child is sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

A word that does not fit its object, or a game that does not work? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
