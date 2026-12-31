# Crochet Patterns: Amigurumi & Stuffed Animals in 3D by Mint

"I want to crochet a little bee tonight, I've never made an animal before." The bee opens right in the chat in 3D so you can turn it and see where the stripes, eyes and wings sit, then you get a round-by-round pattern where every single round has been checked to add up. No account and no payment.

In the Claude apps, open **Plugins** and search for "crochet patterns". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "I'm new to amigurumi. What can I crochet in one evening?"
- "A crochet pattern for a little fox, about five inches tall."
- "My circle is cupping into a bowl when it should lie flat. Why?"
- "Help me design a crochet pattern for a frog from scratch."
- "Convert this pattern from US terms to UK terms."
- "I have bulky chenille instead of worsted cotton. What changes?"
- "Pick up where I left off: CROCHET · fox · on body R8 [30]"

## What is inside

| Part | What it does |
| --- | --- |
| Skill `crochet-patterns` | Verified round-by-round patterns, live stitch-count checking, resizing for DK, worsted or bulky weights, troubleshooting cupping/ruffling/miscounts, and building your own animal from shapes |
| `patterns.md` | Fifteen amigurumi patterns (ghost, bird, mushroom, lemon, heart, bee, octopus, duck, pig, frog, fox, snowman, cactus, dinosaur, sheep), every round checked mathematically |
| `shapes.md` | Balls, eggs, pears, tubes, cones, ovals, elbows, joining openings and proportion rules so custom patterns add up too |
| Connector `mint-free-models` | Opens an object in the 3D viewer so you can check proportions and part placement from every side |

The 3D objects are CC0 models by Kenney, Poly Haven and Quaternius.

## Good to know

- Every pattern in `patterns.md` uses US crochet terms (ask for UK terms any time: US sc = UK dc, US hdc = UK htr, US dc = UK tr).
- Every round in `patterns.md` is verified mathematically so the stitches used match the previous round. Gauge varies by fiber and tension: pin parts in place before sewing.
- **For babies, children under three, and pets:** never use plastic safety eyes, buttons, beads, small detachable dots, loose fringes, or rice/pellet filling (safety eyes can pull through crochet stitches and become a choking hazard). Embroider the eyes with thread, sew every part on twice, weave ends securely before burying them, and leave no loose cords.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.

## What it sends, fetches and runs

- **Sent:** the name of an object that Claude opens, and the words it searches for, go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Nothing about your project or chat is sent there.
- **Fetched:** the 3D model and its picture, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

A stitch count that doesn't add up? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
