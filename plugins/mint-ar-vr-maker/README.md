# AR & VR App Maker: WebXR, Meta Quest & Vision Pro by Mint

"Our armchair in the customer's living room, from a QR code in the shop window." Claude says what works on which phone, builds the page, gives the chair its real size, and helps you make the extra file the iPhone needs, because no browser there has WebXR. A headset project starts the same way: a box in the right size that you can walk around, then hands, light and models. No account with us and no payment.

In the Claude apps, open **Plugins** and search for "AR VR". Once you've added it, look under **Connectors** on the plugin's page: if it doesn't say **Connected**, press **Connect** once. In Claude Code it's in the marketplace `mintdotgg/claude-plugins`.

## Ask for it

- "A QR code that puts our sofa into people's living rooms, on iPhone and Android."
- "Training on Quest 3: our staff changes a filter, with bare hands."
- "Why is there no AR button on my iPhone?"
- "A small VR game. Unity, or is a web page enough?"
- "On Vision Pro I want to lift our engine and take it apart."
- "People feel sick in my showroom. What do I change first?"

## What is inside

| Part | What it does |
| --- | --- |
| Skill `ar-vr-maker` | Chooses the way with you, builds the smallest version you can try on the device, and repairs it |
| `choose.md` | Which way for which goal, and what phones, browsers and headsets can do today |
| `experiences.md` | Product in the room, showroom, training, seated story, small game, label: parts, numbers, what comes first |
| `webxr.md` | Sessions, floor, placing, hands, three.js, React Three Fiber, A-Frame, testing without a headset |
| `headsets.md` | Apps for Quest and Vision Pro: setup, what they can carry, and the way from GLB to USDZ |
| `fixes.md` | Twenty faults: what you see, why, what to change |
| `models.md` | Free 3D models for rooms, training, museums and games, with their heights |
| Connector `mint-free-models` | Searches more than 700 free CC0 models and opens them in 3D |

## Good to know

- Support changes from month to month. The tables are from January 2, 2027, and Claude should check what is newer before you decide on a device.
- Claude doesn't see what you see in the headset. One sentence or a short recording helps more than a screenshot of the code.
- It works best in Claude Code, where Claude sees your project. In a chat you get whole files to paste.
- Don't count on Claude having this chat next time. It gives you a short line to keep; paste it, and you go on from there.
- Made by Mint. Meta Quest is a trademark of Meta, Apple Vision Pro of Apple; neither has anything to do with this plugin.

## What it sends, fetches and runs

- **Sent:** the words Claude searches for and the name of a model that it opens go to `https://mcp.mint.gg/mcp/library`, with the name and version of the app. Your project and your code are not sent there.
- **Fetched:** 3D models and their pictures, from `https://mint.gg`.
- **Counted:** which tool was used, whether it found something and which model was opened, under a random session number, for up to seven years. Never the words you search for. [Privacy](https://docs.mint.gg/privacy)
- **Run:** nothing by itself. There are no hooks, no scripts and no background processes.

Something does not work in your version? [Open an issue](https://github.com/mintdotgg/claude-plugins/issues) or write to hello@mint.gg.
