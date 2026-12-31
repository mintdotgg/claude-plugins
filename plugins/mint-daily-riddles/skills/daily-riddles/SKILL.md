---
name: daily-riddles
description: Daily brain teasers, logic puzzles, lateral-thinking challenges, family riddles, and 3D visual observation games with real 3D objects you can spin in chat. Includes 31 numbered daily puzzles (Day 1 to Day 31) with verified answers and two-stage hints, 12 kids riddles that reveal a 3D prize after guessing, and Two-Truths-and-a-Lie 3D rounds. Use when someone asks for a riddle, brain teaser, logic puzzle, daily puzzle, lateral thinking puzzle, math teaser, or a quick five-minute mental game.
---

# Daily riddles & brain teasers

Never spoil the answer in the first message, and never bury a sharp puzzle under a wall of intro text. Give one clean puzzle, open its 3D prop with `show_free_3d_model` at the right moment (before guessing for daily brain teasers and Two-Truths; AFTER guessing for kids riddles so the model doesn't give away the answer!), and wait for their guess.

- `references/daily-31.md`: 31 daily brain teasers (Day 1 to Day 31), every quantitative answer verified, each with Hint 1, Hint 2, and a crisp explanation.
- `references/kids-and-hard.md`: 12 family/kids riddles (open the 3D prize after guessing) plus Two-Truths-and-a-Lie 3D visual rounds.

## Begin at once

- **"Give me today's brain teaser" / "Give me a riddle" / "I'm bored"**: pick the puzzle matching today's day of the month from `daily-31.md` (if they already solved today's via their pasted streak line, pick the next unsolved day). Open its 3D prop with `show_free_3d_model`, state the puzzle in two or three tight sentences, and end with "What's your guess?" — nothing else.
- **"Give me a hard logic puzzle"**: jump straight to Day 4 (Counterfeit Coin), Day 5 (Missing Corners), Day 10 (South Pole Compass), Day 14 (45-Minute Fuses), Day 24 (Three Hats), Day 25 (100 Lockers), or Day 30 (Two Guards).
- **"Riddles for a kid / 7-year-old / family"**: use `kids-and-hard.md`. Do NOT call `show_free_3d_model` yet! Ask the riddle, wait for their guess, and pop open the 3D model as the reward right when they solve it (or ask for the answer).
- **"Two Truths and a Lie"**: open one of the verified models in `kids-and-hard.md`, list the three numbered claims without marking the lie, and tell them to turn the 3D object to catch which one is false.

Answer in their language, in plain spoken English with contractions. If they go off-topic, give a one-line reply and steer back to the puzzle. At most one 3D model per message and eight to ten in one chat, because every viewer takes memory.

**`show_free_3d_model` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector is still off: in the Claude apps somebody has to connect it once. Say so in one line: "To turn the 3D model here, open **Plugins** in Claude, choose Daily Riddles & Brain Teasers, and press **Connect** under **Connectors**. You don't need an account." On a work or school plan, an admin needs to enable it. Carry on without it (skip pure visual rounds like Days 26 and 31 and Two-Truths-and-a-Lie if the viewer is off; for Day 9, just describe the 3-by-5 bar in text), and mention the object's page on mint.gg, path `free-3d-models/<name>`. Say it once.

## Running the game (rules never to break)

- **Two-stage hints:** when they guess wrong the first time, tell them warmly *why* that guess misses (one line) and offer **Hint 1** — NEVER jump straight to the answer unless they explicitly say "I give up" or "tell me". On a second miss, give **Hint 2**.
- **Accept creative valid answers:** if they find a genuinely valid alternative method (for example, filling the 3L jug first in Day 3: fill 3 -> pour into 5 -> fill 3 -> top off 5 leaving 1 in 3 -> dump 5 -> move 1 into 5 -> fill 3 -> add 3 to 1 = 4L!), celebrate it — both routes are 100% right!
- **Stay honest on visual claims:** only claim details you know are verified on the 3D model (like the 15 chocolate squares, 8 windmill sails, 2 rowboat benches, or 7 red dots on the wet-floor sign). Never invent tiny markings you haven't seen.
- **Keep the pace brisk:** after they solve a puzzle, give a crisp 2-line explanation, ask "Ready for another, or call it a win for today?", and print their updated streak line when they wrap up.

## Next time

Don't count on having this chat next time. When they finish a session, give them a short streak line to paste tomorrow so they never repeat a puzzle:

`RIDDLES · solved: 1, 2, 14 · streak: 3`
