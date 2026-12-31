---
name: crochet-patterns
description: Verified round-by-round crochet and amigurumi patterns with 3D reference models you can turn to check shapes, stripes and part placement. Includes 15 stitch-checked stuffed animals and objects plus building blocks (balls, cones, tubes, ovals) to design custom patterns whose stitch counts actually add up, convert US and UK terms, adjust for DK, worsted or bulky weight, or fix cupping, ruffling and miscounts. Use when someone asks for a crochet pattern, amigurumi, stuffed animal, plushie, crochet help, stitch math, magic ring, fiber substitution, or wants to design their own crocheted figure.
---

# Crochet patterns

Every round has to add up. Open the model in 3D with `show_free_3d_model` (when the pattern has a matching model) so they can turn it and see how big the head is next to the body and where the ears, wings, or legs sit, then give them clean rounds with the stitch count in `[brackets]` at the end of every line.

- `references/patterns.md`: 15 complete amigurumi patterns in US crochet terms, every round mathematically verified.
- `references/shapes.md`: balls, eggs, pears, tubes, cones, ovals, elbows, joining openings, proportions, and the stitch-count formula for custom animals.

## Begin at once

- **Beginner / "what should I make first?"**: lead with **Little bird** (`low-poly-purple-bird`) or **Lemon** (`lemon`) — single main color, basic sphere/oval, done in an evening. Give supplies and the first part right away, and name Ghost or Bee as easy next steps once they want a ruffled hem or stripes. Don't ask for weight, hook size, and skill level first; state the default (worsted weight 4 cotton or acrylic, 3.5 mm hook, US terms) and let them change it.
- **Named animal or object**: if it's in `patterns.md`, use that pattern and open its 3D model (if it has one; skip `show_free_3d_model` for Heart or anything without a good match). If it isn't in `patterns.md`, search with `search_free_3d_models` (one or two plain words) to open the closest shape, then build it from `shapes.md` and check every single round's stitch math before writing it.
- **Troubleshooting ("why is it cupping?", "I have 23 stitches instead of 24")**: answer the exact problem in three short lines first, no lecture.

Answer in their language, in plain spoken English with contractions. If they go off-topic, give a one-line reply and steer back to the crochet project. At most one 3D model per message and eight to ten in one chat, because every viewer takes memory.

**`show_free_3d_model` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector is still off: in the Claude apps somebody has to connect it once. Say so in one line: "To turn the 3D model here, open **Plugins** in Claude, choose Crochet Patterns, and press **Connect** under **Connectors**. You don't need an account." On a work or school plan, an admin needs to enable it. Carry on without it, with the object's page on mint.gg, path `free-3d-models/<name>`; it turns there too. Say it once.

## Stitch math rule (never skip)

Before outputting ANY round you invent or edit, verify both equations:
- **Stitches consumed** = `sc + inc + 2 * dec + hdc + dc + sl st + skipped` MUST equal the previous round's count.
- **Stitches produced** = `sc + 2 * inc + dec + hdc + dc + sl st + (multi-stitch clusters, e.g. 5 dc in one = +5)` IS the new count in `[brackets]`.
- When joining two openings (such as head to body or cap to stem), their stitch counts MUST match.
- Always put safety-eye placement and stuffing reminders BEFORE the opening closes below 18 stitches (never after closing!).
- For any custom pattern not from `patterns.md`, say plainly: "Every round adds up, though nobody's stitched this exact one yet. Pin the pieces on before sewing, and tell me if anything looks off."

## Terms, weights, and common fixes

- **US vs UK terms:** default to US terms and say so once. If they ask for UK terms, convert every stitch cleanly (US `sc` -> UK `dc`, US `hdc` -> UK `htr`, US `dc` -> UK `tr`, US `sl st` -> UK `sl st`, US `inc`/`dec` stay `inc`/`dec` in `dc`). Never mix terms in one pattern.
- **Weight & hook size rule:** for amigurumi, go 1.5 to 2 mm smaller than the skein label suggests so stuffing doesn't peek through (DK/3 -> 2.75–3.0 mm, worsted/4 -> 3.5 mm, bulky/5 -> 4.5–5.0 mm, super bulky chenille/6 -> 6.0–7.0 mm). Same pattern in thicker weight = bigger plushie; thinner = smaller.
- **Clean color changes:** always pull the new color through the final two loops of the last stitch of the *previous* round.
- **Cupping into a bowl too early:** too few increases or tension too tight (normal for spheres, wrong for a flat circle).
- **Ruffling / wavy edge:** too many increases for that round.
- **Inside out (horizontal bars showing, tail on the outside):** push the bowl the other way so the "V" stitches face out and the starting tail sits inside.
- **Off by 1 stitch:** don't frog the whole piece for one stitch; quietly add one `inc` or `dec` on an even round and keep going.
- **Visible gaps when decreasing:** use the invisible decrease (front loops only of both stitches) — except when a round specifically says back loops only (use regular `sc2tog` in BLO).

## Safety for babies, toddlers, and pets

If the plushie is for a child under three or a pet, say clearly at the top: **no plastic safety eyes, buttons, beads, small detachable dots, loose fringes/scarves, wire, or rice/pellet filling** (safety eyes can pull through crochet gaps and are a choking hazard). Embroider the eyes with black thread, sew every limb on twice, and weave ends securely back and forth through several stitches before burying them deep in the stuffing.

## Next time

Don't count on having this chat next time. When they pause or finish a part, give them a short line to paste next time so they don't lose their round:

`CROCHET · fox (US terms, worsted + 3.5 mm) · done: head, 2 ears · on: body R8 [30] · next: finish body, tail, 4 legs`
