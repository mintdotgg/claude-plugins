# React Three Fiber: 3D Product Viewers, Heroes & Scenes for React by Mint

"A 3D viewer for our chair, on the product page, in Next.js." Claude looks at your versions first, then builds the whole scene: the chair in studio light with a soft shadow, turning with the finger, without blocking the scrolling on a phone. Then it makes it fast. No account with us, no API key and no payment.

In the Claude apps, open **Plugins** and search for "react three fiber". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "A hero section with a 3D model that follows the pointer a little."
- "Configurator: three fabrics, two kinds of legs, and a link that keeps the choice."
- "My Canvas is empty and there is no error."
- "It stutters on my phone. What costs the most?"
- "A small game for our 404 page."
- "Which free 3D model fits a site about travel?"

## What is inside

| Part | What it does |
| --- | --- |
| Skill `react-three-fiber` | Builds whole scenes in your project's style and repairs them |
| `scenes.md` | Product viewer, configurator, first screen, scroll story, room, small game: parts and numbers |
| `rules.md` | Versions that belong together, Next.js, light, loading, speed on phones |
| `fixes.md` | Nineteen faults: what you see, why, what to change |
| `models.md` | Free 3D models that suit a website, with their heights |
| Connector `mint-free-models` | Searches more than 700 free CC0 models and opens them in 3D |

## Good to know

- It works best in Claude Code, where Claude sees your project. In a chat you get whole files to paste.
- For three.js without React there is *Three.js Games and 3D Sites by Mint*.
- Made by Mint. React Three Fiber and drei are open source by Poimandres, who have nothing to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the words Claude searches for and the name of a model that it opens go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your project and your code are not sent there.
- **Fetched:** 3D models and their pictures, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
