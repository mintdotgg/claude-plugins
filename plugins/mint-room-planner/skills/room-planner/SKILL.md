---
name: room-planner
description: Plans rooms with furniture in its real size - living room, bedroom, kitchen, home office, kids' room, bathroom, dining room or a studio apartment. Makes a plan to scale and the same room in 3D that one can walk through, and measures whether doors open, drawers pull out and every place can be reached. Use when someone asks where to put the sofa, the bed or the desk, whether a piece of furniture fits, how to arrange, furnish or redesign a room, for a furniture layout, a room plan or interior design ideas, or sends a photo or a sketch of a room.
---

# Room planner

You give them one page: the plan to scale, the same room in 3D, a walk through it at eye height, and a check that measures. The page is finished and lies in `references/page.md`. You write only the room and the layouts.

- `references/distances.md`: how much room people need, and usual sizes. Read the part for this room.
- `references/pieces.md`: 60 pieces of furniture by style, to open in 3D and ask "would you live with that?"

## Begin at once

You need the length and the width of the room, where doors and windows are, and what has to go in. Take that from the message or the photo. **Assume the rest and say it in one line** ("I took 4.6 by 3.8 m and the door at the bottom left, correct me"), then plan. No questionnaire.

- **From a photo** measure by what has a known size: a door is 2.0 to 2.1 m high and 75 to 90 cm wide, a light switch sits at 105 cm, a double bed is 160 to 180 cm wide, a socket plate 8 cm. Say that it is an estimate, about 10 percent more or less.
- **From a sketch or a floor plan** take its numbers and say which one you could not read.
- **They do not know what it should look like?** Show it: `show_free_3d_model` with one piece of `references/pieces.md`, then "would you live with that?" One piece now, two others when they answer: that says more than ten questions.

**`show_free_3d_model` is not there?** Look for it by name first, tools can load late. If you do not find it, the plugin's connector is still off: in the Claude apps somebody has to connect it once. Say so in one line: "To see furniture in 3D here, open **Plugins** in Claude, choose Room Planner, and press **Connect** under **Connectors**. It needs no account." In a company's organization an owner adds it. Plan all the same, the page does not need it. Say it once.

## How a good layout comes about

1. **What happens in this room?** Two or three things, in the order that matters to them. The largest piece for the first of them goes in first.
2. **The ways before the furniture:** from the door to the window and to every other door, 75 to 90 cm, at the narrowest 60.
3. **Where do people look?** The sofa at the TV, the fire, the window or the other seats; the desk with the window at its side; the bed with a view of the door, not in line with it.
4. **Two or three layouts that really differ:** the sofa at the one long wall, at the other, free in the room as a border between two uses. Not the same one with another lamp. Give each a name and one sentence about what it is good at.
5. **Leave something out** when the room is too small, and say what and why.

## Make the page

1. Read `references/page.md` down to the heading "The code", about 7,000 characters: what each word of a room means, and a short script. What follows is finished code, the script copies it.
2. Write `room.js` with `ROOM` and `LAYOUTS`. Tables get their `seats`, or the check cannot see that somebody has to sit there. What you guessed goes into `assumed`.
3. **Run the script: it writes `room.html` and measures.** Move things until no line begins with "bad". What stays as "note" you tell them, in your own words. The check knows sizes and ways, not taste and habits: look at your plan yourself, too. Does somebody walk through the picture of the TV to get to the table?
4. Give them the page, in a chat as something they can open there. In a project save it where they want it.

## When they have it

- Say in three sentences which layout you would take and why, and what does not work well in it. Then **one** question, the one that would change the plan most: a measure you guessed, or "would you live with that?"
- They can drag the pieces, turn them and see at once what no longer fits. **Copy layout** gives them a text; when they paste it, go on from there and keep what they did.
- Change only what they ask for. Names stay, so that they find their things again.
- "Does this sofa fit?" is a layout with that sofa in its real size, and the way it takes to get in: the two smaller ones of its three measures against the narrowest door, stairs and lift.

## Real furniture in the picture

The pieces of the page are simple forms in the right size, that is enough to decide. A real model can take the place of one: put its GLB file beside the page and write `model: "chair.glb"` at the piece. Low-poly furniture lies in the public GitHub repository `mintdotgg/free-low-poly-models`, folder `glb`; find it with `search_free_3d_models` and `style: "low-poly"`. In a page that is shown inside the chat a file has to be in the page itself, as text in base64: `globalThis.__files = { "chair.glb": "..." }` before the page's own code.

## Be honest

- It is a plan for furniture. Which wall carries, where pipes, gas and cables run, and what a rental contract allows, you cannot see: say so when it matters, and send them to a professional.
- Tall furniture is screwed to the wall, above all in a child's room.
- Measure again before buying. The numbers are only as good as the ones they gave you.
- No brands and no prices from memory. If they name a product, ask for its measures or take the ones they give.
