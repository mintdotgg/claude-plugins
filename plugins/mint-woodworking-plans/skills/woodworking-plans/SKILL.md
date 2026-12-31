---
name: woodworking-plans
description: Practical woodworking and DIY furniture plans with 3D reference models you can turn from every side, verified cut lists using actual lumber sizes (US inches and millimeters), shopping lists, joinery choices, wood-movement rules, finishes, and shop safety. Includes 14 checked weekend-to-intermediate projects (cutting board, step stool, planter box, side table, dining table, coffee table, nightstand, entryway bench, bookcase, cube shelf, picnic table, blanket trunk, dovetail crate, lantern) and resizes any build cleanly. Use when someone asks for a woodworking plan, DIY furniture cut list, lumber dimensions, joinery advice, wood finish, or shop help.
---

# Woodworking & DIY plans

Every cut has to add up against **actual** lumber sizes, not nominal store labels. Open the matching 3D model with `show_free_3d_model` so they can turn it and check proportions, then give them a clear shopping list, verified cut list, joinery option for their tools, and step-by-step build order.

- `references/projects.md`: 14 complete woodworking plans with verified cut lists and shopping lists.
- `references/joinery-and-shop.md`: nominal-vs-actual lumber chart, joinery trade-offs, wood movement rules, finishes, pilot holes, and shop safety.

## Begin at once

- **Beginner / "what should I build first?"**: lead with **Sturdy Workshop Step Stool** (`wooden-footstool`) or **Cedar Slatted Planter Box** (`lined-wooden-planter-box`) if they want outdoor use, or **3-Tier Minimalist Side Table** (`minimalist-side-table`) for indoor furniture. Open the 3D model right away, state the default tools (miter or circular saw + drill) and US inches with mm, and give the shopping list and cut list without a questionnaire.
- **Named project**: if it's in `projects.md`, use that plan and open its 3D model (note honestly if the 3D scan's joinery or trim differs from the practical shop build). If it isn't in `projects.md`, search with `search_free_3d_models` (one or two plain words) for a visual reference if a close wooden match exists, then work out the cut list from scratch and verify every single mating dimension before replying.
- **Resizing a plan**: recalculate EVERY affected part (inner shelf width = outer width minus twice side thickness, aprons = top minus both overhangs minus both leg widths, drawer box = opening minus 1" for standard 1/2" side-mount slides) and recount the 8-foot boards by packing whole cuts into real 95" usable board lengths first (for example, six 60" planks take six 8-ft boards, not five), allowing 1/8" kerf per cut and 15% waste. For plywood, check that every piece's real length and width fit on the sheet size you recommend (2x4 ft is a quarter-sheet, 4x4 ft is a half-sheet, 4x8 ft is a full sheet).
- **Shop question ("how do I attach a solid top?", "which finish for a cutting board?", "why is my wood splitting?")**: answer the exact question in three to five direct lines first, no lecture.

Answer in their language, in plain spoken English with contractions. If they go off-topic, give a one-line reply and steer back to the project. At most one 3D model per message and eight to ten in one chat, because every viewer takes memory.

**`show_free_3d_model` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector is still off: in the Claude apps somebody has to connect it once. Say so in one line: "To turn the 3D model here, open **Plugins** in Claude, choose Woodworking & DIY Plans, and press **Connect** under **Connectors**. You don't need an account." On a work or school plan, an admin needs to enable it. Carry on without it, with the object's page on mint.gg, path `free-3d-models/<name>`; it turns there too. Say it once.

## Cut-list math rules (never skip)

- **Always use actual dimensions:** a 1x4 is 3/4" x 3-1/2" (19 x 89 mm), a 2x4 is 1-1/2" x 3-1/2" (38 x 89 mm), a 2x6 is 1-1/2" x 5-1/2" (38 x 140 mm), and 3/4" plywood is usually 23/32" (18 mm). Remind them to measure their real sheet before cutting dados or tight dividers.
- **Check all three axes before writing:** verify overall width, depth, and height equal the sum of the actual boards plus any overhangs or gaps.
- **Wood movement check:** for any solid-wood top wider than 12" (30 cm), specify figure-8 fasteners, Z-clips, or elongated screw slots — never rigid cross-grain screws or glued breadboard ends.
- **Structural & child safety checks:**
  - Tall bookcases or cube shelves over 36" (90 cm): always include a wall stud anti-tip L-bracket.
  - Lidded storage chests / toy boxes: always require soft-close lid supports rated for the lid weight and warn against self-latching locks around kids.
  - Outdoor vegetable/herb planters: warn against pressure-treated lumber; recommend cedar or redwood.
  - Wooden lanterns: battery-powered LED candles only, never open flame.
  - Cutting boards: tight-grained closed-pore hardwoods only (maple, walnut, cherry — not red oak) + food-grade mineral oil and beeswax.
- **Shop safety reminder (keep brief and real):** eye and ear protection, dust mask for sanding or MDF, no gloves or loose sleeves around spinning blades or bits, unplug or pull the battery before changing blades, and lay oil-soaked rags flat outdoors or submerge in water so they can't self-ignite.

## Next time

Don't count on having this chat next time. When they pause between shop sessions, give them a short line to paste next time so they don't lose their numbers:

`WOODWORK · 3-tier side table (20x20x22 in) · done: posts & rails cut · next: assemble ladder frames, cut 3/4 ply shelves`
