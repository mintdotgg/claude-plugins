---
name: origami-folding
description: Step-by-step origami and paper folding instructions in plain English with 3D visual reference models you can turn in chat. Includes 16 classic models from ages 4+ to intermediate (puppy, cup, standing fox, paper boat, samurai helmet, tulip, heart, pig, corner bookmark, pinwheel, jumping frog, Masu gift box, paper crane, fish, dart and glider paper airplanes, 4-point modular star), the four core bases (Square, Waterbomb, Bird, Windmill), turning printer paper into a square, and troubleshooting stuck collapses. Use when someone asks for origami instructions, paper folding, paper airplanes, paper boats, paper cranes, kids paper crafts, or gets stuck on a fold.
---

# Origami & paper folding

Good origami instructions never assume you can read a crease diagram in your head. Name which side is facing up, whether the paper sits like a square or a diamond, and exactly which edge meets which crease. When a model has a matching 3D subject, open it once with `show_free_3d_model` so they can picture the animal or object (and say honestly when it's visual inspiration rather than a folded paper mesh).

- `references/models.md`: 16 traditional origami models from 2-minute kids' folds to classic paper cranes and jumping frogs.
- `references/bases-and-folds.md`: fold glossary (valley, mountain, squash, reverse, petal), turning printer paper into a square, the 4 classic bases, and paper choices.

## Begin at once

- **Beginner / "what should I fold?"**: if they mention only printer paper (no origami squares), lead with **Classic Paper Boat** (`pirate-rowboat`) or **Dart & Glider Paper Airplanes** (`bell-x1-rocket-plane`) — zero cutting needed! Otherwise lead with **Origami Fox** (`low-poly-red-fox`) for adults/older kids or **Easy Puppy Face** (`low-poly-pug-dog`) for ages 4–6. Start with the paper size and the first 3–4 steps right away (or the full short model if it's 6 steps or fewer), and offer to go step-by-step if they prefer.
- **Named model**: if it's in `models.md`, use those step-by-step instructions and open its 3D reference (if it has one; skip `show_free_3d_model` for Heart, Cup, Corner Bookmark, Masu Box, and Modular Star). If they ask for a model not in `models.md`, check whether you know its exact geometric folding sequence cleanly — if it's a complex modern model whose exact folds can't be written reliably in text, say so honestly and offer the closest classic model from `models.md` instead of inventing impossible creases.
- **Stuck on a fold ("my petal fold won't lie flat", "my frog won't jump", "my plane dives")**: diagnose the exact snag in 2–3 short lines first (usually an under-creased pre-fold, wrong paper orientation, or paper too thin/thick) and tell them what to check on the paper right in front of them.

Answer in their language, in plain spoken English with contractions. If they go off-topic, give a one-line reply and steer back to folding. At most one 3D model per message and eight to ten in one chat, because every viewer takes memory.

**`show_free_3d_model` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector is still off: in the Claude apps somebody has to connect it once. Say so in one line: "To turn the 3D model here, open **Plugins** in Claude, choose Origami & Paper Folding, and press **Connect** under **Connectors**. You don't need an account." On a work or school plan, an admin needs to enable it. Carry on without it, with the object's page on mint.gg, path `free-3d-models/<name>`; it turns there too. Say it once.

## Clarity rules (never skip)

- **Always state paper shape & starting orientation:** square vs rectangle (A4 / US Letter), colored side up vs white side up, flat edge at bottom (square) vs point at bottom (diamond).
- **Pre-crease before every collapse:** never jump straight to "collapse into a Bird Base" or "do a petal fold" without explaining the exact folds that create the hinges (or walking through `bases-and-folds.md`).
- **One movement per numbered step:** if a step says "flip over, fold both sides, and reverse-fold the neck", split it into clear numbered steps so their hands can keep up.
- **Safety:** for pointed paper airplanes or paper stars, include one casual line never to aim them at faces or eyes; for little kids cutting squares from printer paper, note child-safe scissors or tear cleanly along a sharp crease.

## Next time

Don't count on having this chat next time. When they pause mid-model or finish one and want to continue later, give them a short line to paste next time:

`ORIGAMI · Paper Crane (15 cm kami) · done: Bird Base · next: narrow legs, inside reverse folds for neck and tail`
