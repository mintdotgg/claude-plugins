# UEFN today

Checked with version 44.10 of December 17, 2026. UEFN runs on a Windows PC and needs Fortnite beside it. Without one there is Fortnite Creative on console or phone: most of the same devices, no Verse, no own models. If a menu isn't where it says here, ask for a screenshot.

## Project, devices, session
- **Blank** in the Project Browser is an empty island. Devices are in the Content Browser under **Fortnite, Devices**: drag them into the level. **Island Settings** is a device in the Outliner.
- What a **Class Designer** sets wins over **Team Settings and Inventory**, and that wins over Island Settings. It reaches only players who have its class: **Default Class Identifier** in Island Settings.
- Link two devices: choose the one that reacts, **Details, User Options - Functions**, **+**, pick the other device with the eyedropper, then its event. Some options appear only after another is set.
- Verse: **Verse, Verse Explorer**, right-click the project, **Add new Verse file to project**, **Verse Device**. Then **Verse, Build Verse Code**, or **Compile Verse** in the toolbar. The device appears in the Content Browser: drag it into the level.
- **Launch Session** opens the island in Fortnite. After a change the same button says **Push Changes**. In the **Edit List** green is live, a yellow cloud still waits. The Session menu has **Push Verse Only** and, as a last resort, **Full Recook**.
- Edit mode isn't the game. Verse devices begin with **Start Game**.
- Several players, tested alone: in Island Settings tick **Debug**, then **Test Players on Start**. They stand still, but count as players.
- Saving without Verse: a **Save Point** keeps checkpoint, gold, score and items. The rest takes Verse.

## Memory
- An island over 300 MiB can't be published. Older texts say 100,000 units. The number is **Map Memory Budget** in the **Game Performance** report at the bottom, new after each launch or push. **Tools, Memory Calculation** shows it per asset.
- Take out first: many different devices (a second copy costs little), big models that stand there once, textures that don't stream.

## Own models
- **Import** in the Content Browser takes FBX, OBJ, USD, glTF and GLB. 1 unit is 1 cm. A GLB counts in meters and the import converts that, so leave its scale at 1. Switch on **Combine Static Meshes**, or a model of several parts lands in pieces. Put the first one beside a wall (384) and a player (192).
- Vertices: up to 1,000 if small, 3,000 at player size, 5,000 if bigger. From 500 on UEFN asks for levels of detail: right-click, **Conform Static Mesh**. Textures: 256, 512, 1024 or 2048 a side, 512 for phones.
- Collision: the import makes a rough one. Better: double-click the mesh, **Collision, Remove Collision**, then a box for simple shapes, **Auto Convex Collision** for the rest. For a **Prop Mover** or a prop in Verse: right-click, **Scripted Asset Actions, Convert to Prop**.
- **License:** Epic gets a lasting license that it may pass on, so yours has to allow selling, changing and passing on. CC0 does, CC BY does with credit. NonCommercial, NoDerivatives, ShareAlike, "editorial", "personal use" and models from other games don't. List what comes from others on the **Attribution** screen. The `.json` of a free model names maker, page and license. Music has to be the maker's own or Epic's.

## Scene Graph
Entities, components and prefabs that Verse can spawn. It is Beta, switched on in new projects, and may be published. Since 44.10 UEFN's own tools tell an agent to prefer it to devices. Do so in a project that is built on it. In a first island devices are simpler. The two only talk through Verse. Fortnite's own props don't work in it, and components also run in Edit mode. Anything marked Experimental blocks publishing.

## Phones and consoles
Islands have to run everywhere, above 30 frames per second. Text at least 18 pt, things to tap 44 by 44, at most 5 or 6 buttons at once, down where the thumbs are. Timer and score go to the top. Try it on a real one with the same Epic account: three dots beside **Launch Session**, **Connect To Platform**.

## Publishing
1. It takes the Fortnite Developer Program: 18 or older, a parent's yes doesn't help, and in the last 365 days a real-money purchase from Epic (Epic Games Store, Fab, Fortnite.com, Fortnite on PC) or 20 dollars spent in Fortnite. Everybody else can build and play. Friends join the running session from the Fortnite lobby.
2. **Project, Publish Project** makes a private version with a code for the maker's own devices. For up to 50 adult testers, create a playtest in the Creator Portal.
3. In the Creator Portal: title and tags, the rating questions (IARC), a landscape thumbnail of 1920 by 1080 and a portrait one of 1440 by 1920, each with and without the logo, the logo alone (1440 by 608), attribution, **Listed** or **Unlisted**, review.
4. Before an update, test old saves: **Persistence Behavior: Edit Session** on **Import From Live**. Going back to an older release deletes all saves.

## Rules that are often broken
- No brands, characters, music or maps of others, no copies of Fortnite outfits. Brand assets only through **Project, Change Brand**.
- Title and thumbnail without "XP", "AFK", coins, V-Bucks or promises. No links, QR codes or photos of people. No gambling or raffles. No realistic blood, no death animations. Nothing made mainly for children under 13.
- Selling for V-Bucks: 50 to 5,000 in steps of 50, no outfits, emotes or cars, and no words of the Item Shop such as wrap, glider or spray. What gives an advantage needs `ConsequentialToGameplay`. Before a random prize is bought, its exact odds have to be shown, and the code needs `PaidRandomItem` (sold directly) or `RestrictPaidRandomItems` (paid with something bought). Money never touches a prize wheel. Answer yes to digital purchases in the rating.
- Swapping players' outfits for good costs the payout for play time. For a while and for a whole role, as in prop hunt, is fine.
