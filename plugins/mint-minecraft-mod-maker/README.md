# Mod Maker for Minecraft: Data Packs, Fabric, NeoForge & Bedrock Add-Ons by Mint

"I want a staff that shoots lightning." Claude asks what you play on and which number stands on the main menu. Then it picks the smallest way: in Java a data pack that nobody else has to install, in Bedrock an add-on that also runs on your phone. You get every file whole, the folder it goes into, the command to type and what you should see. If nothing happens, you read the log together. No account with us and no payment.

In the Claude apps, open **Plugins** and search for "Minecraft". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "My son wants a boss in his world. We play on a tablet."
- "Ruby ore with a pickaxe and a sword, Java 26.4.1, Fabric."
- "Zombies should sometimes drop a diamond."
- "My old data pack doesn't work any more since the update."
- "A minigame for 8 people on my server, the last one standing wins."
- "Here is my line from yesterday: ..."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `minecraft-mod-maker` | Finds edition and version, chooses the smallest way and builds it with you, one thing at a time |
| `projects.md` | Ten things people want, from an ore to a dimension: the way, the numbers, what comes first |
| `java.md` | Data packs, resource packs, Fabric, NeoForge and Paper in 26.4, and what was renamed in 2026 |
| `bedrock.md` | Behavior and resource packs, scripts, phones and consoles in 26.70 |
| `fixes.md` | Twenty faults: what you see, why, what to change |
| `models.md` | Free 3D models by theme, and how they get into the game |
| Connector `mint-free-models` | Searches more than 700 free CC0 models and opens them in 3D |

## Good to know

- It was written for Java 26.4.1 and Bedrock 26.71, on January 2, 2027. With an older version say the number, and Claude writes for that one.
- Claude doesn't see your game and can't start it. A screenshot or the first error line makes the answer much better.
- A 3D model can't simply become a block or a mob. `models.md` says what works instead.
- Try everything in a test world first, and keep a copy of the world you love.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.
- Made by Mint. This is not an official Minecraft product, and it is not approved by or associated with Mojang or Microsoft. The name belongs to Mojang and Microsoft.

## What it sends, fetches and runs

- **Sent:** the words Claude searches for and the name of a model that it opens go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your project and your code are not sent there.
- **Fetched:** 3D models and their pictures, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
