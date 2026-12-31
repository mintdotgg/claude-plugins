# English Speaking Practice: Conversation & Exam Cards in 3D by Mint

"Describe a journey that did not go as planned." A suitcase opens in the chat, you have one minute to think, and then you talk. Claude tells you what came across, one thing you did well and two things to fix. Then you say it again, and that's when it sticks. No account, no API key and no payment.

In the Claude apps, open **Plugins** and search for "English speaking practice". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "Let me practice speaking English."
- "My IELTS speaking test is on January 23. Can we do a card every day?"
- "A whole practice test, please, no help in between."
- "Just talk with me. I'm a beginner."
- "I have a job interview in English next week."
- "Speaking tasks for my class, intermediate, 20 minutes."
- "Here is my speaking line: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `english-speaking` | A card, your answer, two repairs, the same again, a discussion. A line to keep for tomorrow |
| `cards.md` | Thirty-one cards with an object, three questions to discuss and five useful phrases each. Tasks for describing, comparing, explaining and role play |
| `feedback.md` | How an answer is answered, which mistake comes first, what the speaking part of an examination wants, three levels |
| Connector `mint-free-models` | Opens an object in the 3D viewer. It also searches more than 700 free models |

The objects are CC0 models by Kenney, Poly Haven, Quaternius and the Smithsonian. The cards are our own.

## Good to know

- Claude reads your words; it can't hear your pronunciation, not even in voice mode.
- It is not an examiner. A band that it names is a guess with reasons, and it says so.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.
- Made by Mint. IELTS is a trademark of its owners, who have nothing to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. What you say is not sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

A card that does not work, or a correction that is wrong? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
