# Blender Scripting: Python Add-ons, Geometry Nodes & Batch Export by Mint

"Two hundred FBX files from a supplier. I need GLBs for our website, under 15,000 triangles, and a list of the broken ones." Claude asks for your Blender version and the folder, writes the script, tries it on one file with you, and then lets it run over all of them. At the end there is a table with the size, the triangles and the faults of every file. No account with us, no payment. Blender itself is free, too.

In the Claude apps, open **Plugins** and search for "blender scripting". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "A shelf from numbers: 80 cm wide, 180 high, six boards. I want to change them later."
- "Every collection in my scene as its own GLB."
- "My scatter script stopped in 5.2: id properties not supported for this type."
- "A button in the sidebar that renames, centers and exports what I have selected."
- "Geometry nodes from Python: stairs with a slider for the number of steps."
- "A turntable of each of our 40 products, all in the same light."

## What is inside

| Part | What it does |
| --- | --- |
| Skill `blender-scripting` | Writes the script for your version, tries one file first, checks the result by numbers |
| `tasks.md` | Ten jobs: the way that works, numbers, what goes wrong |
| `api.md` | What was renamed or removed from 4.5 to 5.3, and what replaces it |
| `addons.md` | An add-on with a panel, as an extension, up to sharing it |
| `geometry-nodes.md` | Node groups made and changed by a script |
| `fixes.md` | Twenty-six faults and seven more in add-ons: the error text, why, what to change |
| `models.md` | Free 3D models to try a script on, with their heights |
| Connector `mint-free-models` | Searches more than 700 free CC0 models and opens them in 3D |

## Good to know

- It writes for Blender 5.2 LTS and 5.3, and knows what is different in 4.5 LTS. Say which one you have.
- Claude doesn't see your viewport. In Claude Code it can run Blender in the background if you allow it, and read the numbers. In a chat you paste the script and send back the error or a screenshot.
- Work on a copy. A script changes two hundred files as quickly as one.
- To learn modeling by hand there is *Learn Blender: 3D Modeling Lessons & Daily Practice by Mint*.
- Made by Mint. Blender is a registered trademark of the Blender Foundation, which has nothing to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the words Claude searches for and the name of a model that it opens go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your project and your code are not sent there.
- **Fetched:** 3D models and their pictures, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
