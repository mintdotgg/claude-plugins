# The page: what you write, how to build and measure it

Read down to the heading "The code". Below it is finished code, to be copied by the script and not read.

## What you write: room.js

`ROOM` once, then `LAYOUTS`, a list of `{ name, why, items }`. All numbers are centimeters, or inches when `units` is `"in"`; then the page shows feet and inches. The plan is seen from above: `x` runs from left to right, `y` from top to bottom, 0, 0 is the inner corner at the top left. Walls are called as they lie on the plan: `top`, `right`, `bottom`, `left`.

```js
const ROOM = {
  title: "Living room", units: "cm", width: 460, depth: 380, height: 250, floor: "#c8a47c", walls: "#efe8dc",
  // A room with a corner missing: cut: { corner: "bottom-right", width: 160, depth: 120 }
  openings: [
    { type: "door", wall: "bottom", at: 30, width: 85, hinge: "start", opens: "in" },   // at: from the left or the top end of the wall
    { type: "window", wall: "top", at: 130, width: 200, sill: 85, height: 130 },
  ],
};
const LAYOUTS = [
  { name: "Around the TV", why: "The sofa looks at the TV, the way from the door to the window stays free.", items: [
    { type: "tv-stand", wall: "right", at: 110, w: 160, name: "TV unit" },
    { type: "tv", on: "TV unit", w: 125 },
    { type: "sofa", x: 135, y: 190, w: 210, faces: "right", color: "#6f8579" },
    { type: "coffee-table", before: "sofa", gap: 45, w: 100, d: 55 },
    { type: "rug", under: "coffee-table", w: 230, d: 160, color: "#d9c3a5" },
    { type: "armchair", x: 285, y: 75, faces: 20, color: "#c98a5b" },
    { type: "bookshelf", wall: "bottom", at: 330, w: 80 },
    { type: "floor-lamp", x: 298, y: 348 },
    { type: "plant", x: 425, y: 45 },
  ] },
];
```

| In ROOM | |
| --- | --- |
| `width`, `depth`, `height` | Inside measures: left to right, top to bottom, floor to ceiling |
| `assumed` | What you guessed, in a few words. It stands under the title: "door 85 cm, TV 55 inches" |
| `floor`, `walls` | Colors as `#rrggbb`. The floor is wooden boards; `tiles: true` makes tiles of it |
| `cut` | A room with a corner missing: `{ corner: "bottom-right", width: 160, depth: 120 }`. The two walls that come from it are `inner-h` and `inner-v` |
| `openings` | `{ type, wall, at, width }`. `type`: `door`, `sliding-door`, `opening`, `window`, or `closet` for a built-in one behind the wall, with sliding doors. `at`: from the left end of the wall, or from its top end. The first door is the one people come in by. Doors: `hinge` `"start"` or `"end"` of that stretch, `opens` `"in"` or `"out"`. Windows: `sill`, `height` |

Each piece in `items` has a `type` and, if you like, `name`, `w` (along its front), `d` (from front to back), `h`, `color`. Without a size it has the usual one. Then one of these says where it stands:

| | |
| --- | --- |
| `wall: "top", at: 120` | With its back to that wall, 120 from the wall's left or top end. Without `at` in the middle. It stands 3 cm (an inch) from the wall, `gap` changes that |
| `before: "sofa", gap: 45` | In front of another piece, in its middle; `shift` moves it sideways |
| `under: "coffee-table"` | A rug under a piece |
| `on: "tv-stand"` | A TV or a lamp on a piece |
| `x: 240, y: 180, faces: "up"` | Its middle, and where its front looks on the plan: `down`, `left`, `up`, `right`, or degrees from down clockwise: 20 is turned a little to the left side of the plan |

Other pieces are named by their `name`, or by their `type`. Write the piece it refers to first.

**Chairs:** a table comes without them. `seats: 4` puts four around a `dining-table` or `round-table`; they go along when it moves, and the check measures behind each one. At a round table `seatsFrom: 45` puts them on the diagonals. `chair: { color: "#3f6b5c" }` changes them. A `desk` or a `vanity` gets its seat with `{ type: "office-chair", before: "desk" }` or `{ type: "stool", before: "vanity" }`: it looks at it and stands a little under it.

**Types with their usual size** (width x depth x height in centimeters): `sofa` 200 x 90 x 82, `corner-sofa` 260 x 190 x 82, `armchair` 80 x 82 x 82, `chair` 45 x 50 x 84, `office-chair` 62 x 62 x 98, `stool` 40 x 40 x 46, `bar-stool` 40 x 40 x 72, `bench` 120 x 40 x 45, `pouf` 55 x 55 x 38, `coffee-table` 110 x 60 x 40, `side-table` 45 x 45 x 52, `dining-table` 160 x 90 x 75, `round-table` 110 x 110 x 75, `desk` 140 x 70 x 74, `vanity` 90 x 42 x 76, `bed-double` 170 x 212 x 100, `bed-single` 98 x 208 x 90, `bunk-bed` 100 x 210 x 165, `crib` 70 x 130 x 90, `nightstand` 45 x 40 x 50, `wardrobe` 180 x 60 x 215, `dresser` 120 x 48 x 85, `sideboard` 160 x 42 x 78, `tv-stand` 160 x 40 x 48, `bookshelf` 80 x 30 x 190, `shelf` 90 x 24 x 4, `tv` 125 x 8 x 72, `rug` 230 x 160 x 1.2, `floor-lamp` 40 x 40 x 160, `table-lamp` 28 x 28 x 46, `ceiling-lamp` 50 x 50 x 34, `plant` 50 x 50 x 130, `mirror` 60 x 5 x 160, `fireplace` 130 x 40 x 110, `piano` 150 x 62 x 122, `kitchen` 240 x 62 x 91, `island` 180 x 90 x 91, `fridge` 60 x 66 x 185, `stove` 60 x 62 x 91, `washing-machine` 60 x 60 x 85, `bathtub` 170 x 75 x 58, `shower` 90 x 90 x 205, `toilet` 38 x 62 x 80, `washbasin` 70 x 48 x 85, `radiator` 100 x 12 x 60, `box` 60 x 60 x 60.

Special words: `side: "left"` or `"right"` for the long part of a `corner-sofa`, as one sees it from the front; `sliding: true` for a `wardrobe`; `frame` for the color of a bed's frame; `lift` for how high something hangs, a `shelf`, a `mirror`, a cabinet, a `ceiling-lamp`; `model` for a GLB file in place of the simple form. Something that is not in the list is a `box` with a `name` and its size. If its form matters, describe it in `room.js` as well: `const MORE = { aquarium: { w: 120, d: 45, h: 130, color: "#5b8fa8", make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, d, 1]] } };`. Each part is: `"b"` box, `"c"` column or `"e"` egg, its color, middle to the right, height of its foot, middle to the front, width, height, depth, roundness.

## Build and measure

Save this as `build.mjs` beside your `room.js` and fill in its two dots: `PAGE` is the path of this file. `CDN` is jsDelivr's folder of the package `three` in version 0.184.0, that is host, registry and name with version, without a slash at the end; the 3D view is loaded from there. Then let Node.js run it. It writes `room.html` beside itself and says for each layout what the page would say. "bad" does not work: change the layout and run it again. "note" is worth a thought: tell the user.

```js
import fs from "node:fs";
const PAGE = "...", CDN = "...";
const here = name => new URL(name, import.meta.url), all = fs.readFileSync(PAGE, "utf8"), room = fs.readFileSync(here("room.js"), "utf8");
const code = all.slice(all.lastIndexOf("\n## The code"));
let page = code.slice(code.indexOf("```html") + 8, code.lastIndexOf("```"));
page = page.slice(0, page.indexOf("const ROOM = {")) + room.trim() + "\n\n" + page.slice(page.indexOf("// ---------- 2."));
page = page.replace("THREE_MODULE", CDN + "/build/three.module.js").replace("THREE_ADDONS", CDN + "/examples/jsm/");
fs.writeFileSync(here("room.html"), page);
fs.writeFileSync(here("measure.mjs"), page.slice(page.indexOf("const ROOM = {"), page.indexOf("// ---------- 5.")) + "\nexport { ROOM, LAYOUTS, check, metric };\n");
const { ROOM, LAYOUTS, check, metric } = await import("./measure.mjs");
for (const layout of LAYOUTS) {
  const said = check(metric(ROOM), layout);
  console.log(layout.name + (said.length ? "" : ": everything fits"));
  for (const one of said) console.log("  " + one.level + ": " + one.text);
}
```

The script copies the code below as it is. Do not change it.

## The code

```html
<!doctype html>
<html lang="en">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Room plan</title>
<style>
  * { box-sizing: border-box; margin: 0; }
  body { font: 16px/1.45 system-ui, sans-serif; color: #2b2926; background: #f7f4ee; }
  main { display: grid; grid-template-columns: minmax(0, 1fr) 320px; gap: 20px; max-width: 1240px; margin: 0 auto; padding: 18px; }
  header { grid-column: 1 / -1; display: flex; flex-wrap: wrap; gap: 8px 16px; align-items: baseline; }
  h1 { font-size: 26px; } #area, #assumed { color: #6b655c; } #assumed { flex-basis: 100%; font-size: 14px; } #assumed:empty { display: none; } .above { opacity: 0.45; pointer-events: none; } .row { display: flex; flex-wrap: wrap; gap: 8px; }
  button { font: inherit; min-height: 44px; padding: 8px 14px; border: 1px solid #cfc7b9; border-radius: 10px; background: #fff; color: inherit; cursor: pointer; }
  button[aria-pressed="true"] { background: #2b2926; border-color: #2b2926; color: #fff; } button:focus-visible, .piece:focus-visible { outline: 3px solid #1f6feb; outline-offset: 2px; }
  #stage { position: relative; background: #fff; border: 1px solid #e2dbcf; border-radius: 14px; overflow: hidden; } #plan svg { display: block; width: 100%; max-height: 74vh; }
  #space { height: min(72vh, 640px); touch-action: none; } #space canvas { width: 100% !important; height: 100% !important; display: block; } #steps { position: absolute; right: 12px; bottom: 12px; } #steps button { width: 56px; height: 56px; font-size: 22px; touch-action: none; user-select: none; }
  #hint { color: #6b655c; font-size: 14px; } .bar { display: flex; flex-wrap: wrap; gap: 10px 16px; align-items: center; justify-content: space-between; margin-bottom: 10px; }
  aside { display: grid; gap: 14px; align-content: start; } #verdict { font-weight: 650; padding: 10px 12px; border-radius: 10px; background: #e3f1e4; } #verdict[data-level="note"] { background: #fdf0d2; } #verdict[data-level="bad"] { background: #fbdfd9; }
  #say { list-style: none; padding: 0; display: grid; gap: 6px; } #say button { width: 100%; text-align: left; font-size: 14px; border-left: 5px solid #e0a526; } #say [data-level="bad"] button { border-left-color: #cf4a34; }
  #piece { display: grid; gap: 6px; padding: 12px; background: #fff; border: 1px solid #e2dbcf; border-radius: 10px; font-size: 14px; } #piece[hidden] { display: none; } textarea { width: 100%; height: 90px; font: 12px/1.4 ui-monospace, monospace; padding: 8px; border: 1px solid #cfc7b9; border-radius: 8px; } [hidden] { display: none !important; }
  .grid { stroke: #00000014; stroke-width: 1; } .arc { fill: none; stroke: #8d8579; stroke-width: 1.4; stroke-dasharray: 5 4; } .piece { cursor: grab; touch-action: none; } .piece rect, .piece ellipse { stroke: #00000030; stroke-width: 0.8; } .piece .ring { fill: none; stroke: none; } .piece[data-level="note"] .ring { stroke: #e0a526; stroke-width: 2.4; } .piece[data-level="bad"] .ring { stroke: #cf4a34; stroke-width: 3; } .piece[aria-pressed="true"] .ring { stroke: #1f6feb; stroke-width: 3; }
  .name { text-anchor: middle; font-family: system-ui, sans-serif; font-weight: 600; fill: #2b2926; paint-order: stroke; stroke: #ffffffd9; stroke-width: 3; pointer-events: none; } .far { text-anchor: middle; font-family: system-ui, sans-serif; font-weight: 600; fill: #2b2926; paint-order: stroke; stroke: #ffffff; stroke-width: 4; pointer-events: none; } .dim { stroke: #6b655c; stroke-width: 1.4; } .way { stroke: #1f6feb; stroke-width: 2; stroke-dasharray: 6 4; pointer-events: none; }
  @media (max-width: 860px) { main { grid-template-columns: minmax(0, 1fr); padding: 12px; } #space { height: 50vh; } h1 { font-size: 22px; } }
</style>
<main>
  <header><h1 id="title"></h1><span id="area"></span><svg id="pen" width="0" height="0" aria-hidden="true"></svg><p id="assumed"></p></header>
  <section>
    <div class="bar"><div class="row" id="layouts" role="group" aria-label="Layouts"></div><div class="row" id="views" role="group" aria-label="Views"><button type="button" data-view="plan">Plan</button><button type="button" data-view="space">3D</button><button type="button" data-view="walk">Walk in</button></div></div>
    <div id="stage"><div id="plan"></div><div id="space" hidden></div><div id="steps" class="row" hidden><button type="button" data-step="back" aria-label="Step back">↓</button><button type="button" data-step="on" aria-label="Walk on">↑</button></div></div>
    <p id="hint" role="status"></p>
  </section>
  <aside><p id="why"></p><p id="verdict"></p><ul id="say"></ul><div id="piece" hidden></div><div class="row"><button type="button" id="save">Save picture</button><button type="button" id="give">Copy layout</button><button type="button" id="reset">Start again</button></div><textarea id="text" aria-label="This layout as text" readonly hidden></textarea></aside>
</main>
<script type="importmap">{ "imports": { "three": "THREE_MODULE", "three/addons/": "THREE_ADDONS" } }</script>
<script type="module">
// ---------- 1. The room and the layouts: only this part changes ----------
// Centimeters, seen from above. x runs from left to right, y from top to bottom; 0, 0 is the inner corner at the top left.
// units "in" takes inches instead and shows feet and inches.
const ROOM = {
  title: "Living room", units: "cm", width: 460, depth: 380, height: 250, floor: "#c8a47c", walls: "#efe8dc",
  // A room with a corner missing: cut: { corner: "bottom-right", width: 160, depth: 120 }
  openings: [
    { type: "door", wall: "bottom", at: 30, width: 85, hinge: "start", opens: "in" },   // at: from the left or the top end of the wall
    { type: "window", wall: "top", at: 130, width: 200, sill: 85, height: 130 },
  ],
};
const LAYOUTS = [
  { name: "Around the TV", why: "The sofa looks at the TV, the way from the door to the window stays free.", items: [
    { type: "tv-stand", wall: "right", at: 110, w: 160, name: "TV unit" },
    { type: "tv", on: "TV unit", w: 125 },
    { type: "sofa", x: 135, y: 190, w: 210, faces: "right", color: "#6f8579" },
    { type: "coffee-table", before: "sofa", gap: 45, w: 100, d: 55 },
    { type: "rug", under: "coffee-table", w: 230, d: 160, color: "#d9c3a5" },
    { type: "armchair", x: 285, y: 75, faces: 20, color: "#c98a5b" },
    { type: "bookshelf", wall: "bottom", at: 330, w: 80 },
    { type: "floor-lamp", x: 298, y: 348 },
    { type: "plant", x: 425, y: 45 },
  ] },
];

// ---------- 2. Furniture: usual size and how it is put together ----------
// Each part: shape (b box, c column, e egg), color, middle x, height of its foot, middle z, width, height, depth, roundness. z looks to the front.
const WOOD = "#a9764a", DARK = "#4b3a2f", WHITE = "#f4f1ea", METAL = "#8c9096", LINEN = "#f3ede1", BLACK = "#26282c", GLASS = "#bcd3dc";
const legs = (w, d, h, r = 2.5, c = DARK, inset = 6) => [[-1, -1], [1, -1], [-1, 1], [1, 1]].map(([x, z]) => ["c", c, x * (w / 2 - inset), 0, z * (d / 2 - inset), r * 2, h, r * 2]);
const doors = (n, w, d, h, foot, c, knob = METAL) => Array.from({ length: n }, (_, i) => { const one = w / n; return [["b", c, -w / 2 + one * (i + 0.5), foot + 1, d / 2, one - 1, h - foot - 2, 2, 0.6], ["b", knob, -w / 2 + one * (i + (i % 2 ? 0.12 : 0.88)), foot + (h - foot) * 0.5, d / 2 + 2, 1.4, 14, 1.6, 0.6]]; }).flat();
const drawers = (rows, cols, w, d, h, foot, c, knob = METAL) => Array.from({ length: rows * cols }, (_, i) => { const one = w / cols, high = (h - foot - 3) / rows, x = -w / 2 + one * ((i % cols) + 0.5), y = foot + high * Math.floor(i / cols); return [["b", c, x, y + 0.5, d / 2, one - 1, high - 1, 2, 0.6], ["b", knob, x, y + high / 2 - 0.7, d / 2 + 2, 12, 1.4, 1.6, 0.6]]; }).flat();
const seat = (w, d, h, c, n, arm = 18) => { const inner = w - arm * 2, one = inner / n, sit = Math.min(43, h * 0.55), back = 20; return [
  ["b", c, 0, 8, 0, w, sit - 22, d, 5], ["b", c, 0, 8, -d / 2 + back / 2, w, h - 8, back, 7], ["b", c, -w / 2 + arm / 2, 8, 0, arm, h * 0.68 - 8, d, 7], ["b", c, w / 2 - arm / 2, 8, 0, arm, h * 0.68 - 8, d, 7],
  ...Array.from({ length: n }, (_, i) => [["b", tone(c, 8), -inner / 2 + one * (i + 0.5), sit - 15, back / 2 - 1, one - 1.5, 15, d - back - 3, 5], ["b", tone(c, 5), -inner / 2 + one * (i + 0.5), sit, -d / 2 + back + 6, one - 3, h - sit - 2, 14, 6]]).flat(), ...legs(w, d, 9, 2)]; };
const tone = (hex, by) => { const n = parseInt(hex.slice(1), 16), f = v => Math.max(0, Math.min(255, Math.round(v + by * 2.55))); return "#" + [n >> 16, (n >> 8) & 255, n & 255].map(v => f(v).toString(16).padStart(2, "0")).join(""); };

const PIECES = {
  sofa: { w: 200, d: 90, h: 82, color: "#7d8a92", make: (w, d, h, c) => seat(w, d, h, c, w > 230 ? 4 : w > 175 ? 3 : 2) },
  "corner-sofa": { w: 260, d: 190, h: 82, color: "#9a8f80", long: 95, make: (w, d, h, c, o) => { const s = o.side === "left" ? -1 : 1, b = 95; return [...seat(w, b, h, c, 3).map(p => [p[0], p[1], p[2], p[3], p[4] - d / 2 + b / 2, ...p.slice(5)]), ["b", c, s * (w / 2 - 47), 8, b / 2, 94, 21, d - b, 5], ["b", tone(c, 8), s * (w / 2 - 47), 29, b / 2, 88, 14, d - b - 3, 5]]; } },
  armchair: { w: 80, d: 82, h: 82, color: "#c08457", make: (w, d, h, c) => seat(w, d, h, c, 1, 13) },
  chair: { w: 45, d: 50, h: 84, color: WOOD, make: (w, d, h, c) => [["b", tone(c, 10), 0, 43, 0, w, 4, d - 4, 2], ["b", c, 0, 60, -d / 2 + 3, w - 4, h - 60, 3, 1.4], ["c", c, -w / 2 + 4, 0, -d / 2 + 3, 3.4, h - 4, 3.4], ["c", c, w / 2 - 4, 0, -d / 2 + 3, 3.4, h - 4, 3.4], ["c", c, -w / 2 + 4, 0, d / 2 - 6, 3.4, 44, 3.4], ["c", c, w / 2 - 4, 0, d / 2 - 6, 3.4, 44, 3.4]] },
  "office-chair": { w: 62, d: 62, h: 98, color: "#3f4650", make: (w, d, h, c) => [["b", c, 0, 44, 2, 50, 8, 48, 4], ["b", c, 0, 54, -22, 46, h - 54, 7, 4], ["c", METAL, 0, 8, 0, 5, 38, 5], ["b", BLACK, 0, 5, 0, w - 4, 4, 6, 2], ["b", BLACK, 0, 5, 0, 6, 4, d - 4, 2]] },
  stool: { round: true, w: 40, d: 40, h: 46, color: WOOD, make: (w, d, h, c) => [["c", tone(c, 8), 0, h - 5, 0, w, 5, d], ...legs(w, d, h - 5, 1.8, c, 7)] },
  "bar-stool": { round: true, w: 40, d: 40, h: 72, color: WOOD, make: (w, d, h, c) => [["c", tone(c, 8), 0, h - 5, 0, w, 5, d], ...legs(w, d, h - 5, 1.8, c, 7)] },
  bench: { w: 120, d: 40, h: 45, color: WOOD, make: (w, d, h, c) => [["b", c, 0, h - 6, 0, w, 6, d, 2], ...legs(w, d, h - 6, 2.2, DARK)] },
  pouf: { round: true, w: 55, d: 55, h: 38, color: "#c9a06c", make: (w, d, h, c) => [["e", c, 0, 0, 0, w, h, d]] },
  "coffee-table": { w: 110, d: 60, h: 40, color: WOOD, make: (w, d, h, c) => [["b", c, 0, h - 4, 0, w, 4, d, 1.5], ["b", tone(c, -6), 0, 12, 0, w - 16, 2, d - 14, 0.8], ...legs(w, d, h - 4, 2, DARK)] },
  "side-table": { round: true, w: 45, d: 45, h: 52, color: WOOD, make: (w, d, h, c) => [["c", c, 0, h - 3, 0, w, 3, d], ["c", DARK, 0, 2, 0, 4, h - 5, 4], ["c", DARK, 0, 0, 0, w * 0.6, 2.5, d * 0.6]] },
  "dining-table": { w: 160, d: 90, h: 75, color: WOOD, make: (w, d, h, c) => [["b", c, 0, h - 4, 0, w, 4, d, 1.5], ...legs(w, d, h - 4, 3, tone(c, -10), 8)] },
  "round-table": { w: 110, d: 110, h: 75, color: WOOD, round: true, make: (w, d, h, c) => [["c", c, 0, h - 4, 0, w, 4, d], ["c", tone(c, -10), 0, 3, 0, 10, h - 7, 10], ["c", tone(c, -10), 0, 0, 0, w * 0.5, 4, d * 0.5]] },
  desk: { w: 140, d: 70, h: 74, color: WOOD, make: (w, d, h, c) => (w < 115 ? [["b", c, 0, h - 3.5, 0, w, 3.5, d, 1.2], ["b", tone(c, 12), 0, h - 14, -1, w - 14, 10, d - 6, 0.8], ...legs(w, d, h - 3.5, 2, DARK, 5)] : [["b", c, 0, h - 3.5, 0, w, 3.5, d, 1.2], ["b", tone(c, 14), w / 2 - 22, 6, -2, 38, h - 11, d - 10, 1], ...drawers(3, 1, 38, d - 10, h - 5, 7, tone(c, 18)).map(p => [p[0], p[1], p[2] + w / 2 - 22, p[3], p[4] - 2, ...p.slice(5)]), ["b", DARK, -w / 2 + 3, 0, 0, 4, h - 4, d - 8, 1]]) },
  vanity: { w: 90, d: 42, h: 76, color: WHITE, make: (w, d, h, c) => [["b", c, 0, h - 3, 0, w, 3, d, 1], ["b", tone(c, -4), 0, h - 15, -1, w - 6, 12, d - 5, 0.8], ["b", METAL, 0, h - 9.5, d / 2 - 2.5, 10, 1.4, 1.6, 0.6], ...legs(w, d, h - 3, 1.8, WOOD, 5), ["e", WOOD, 0, h + 2, -d / 2 + 5, w * 0.62, 62, 3], ["e", "#dfe8ec", 0, h + 5, -d / 2 + 6.2, w * 0.54, 56, 3]] },
  "bed-double": { w: 170, d: 212, h: 100, color: "#8fa3b5", make: (w, d, h, c, o) => [["b", o.frame || WOOD, 0, 0, 0, w, 28, d, 3], ["b", o.frame || WOOD, 0, 0, -d / 2 + 4, w, h, 8, 3], ["b", LINEN, 0, 26, 3, w - 8, 22, d - 14, 6], ["b", c, 0, 38, d * 0.13, w - 2, 14, d * 0.7, 6], ...[-1, 1].map(s => ["b", WHITE, s * w * 0.23, 46, -d / 2 + 34, w * 0.4, 13, 42, 6])] },
  "bed-single": { w: 98, d: 208, h: 90, color: "#c7a17a", make: (w, d, h, c, o) => [["b", o.frame || WOOD, 0, 0, 0, w, 28, d, 3], ["b", o.frame || WOOD, 0, 0, -d / 2 + 4, w, h, 8, 3], ["b", LINEN, 0, 26, 3, w - 8, 20, d - 14, 6], ["b", c, 0, 36, d * 0.13, w - 2, 14, d * 0.7, 6], ["b", WHITE, 0, 44, -d / 2 + 34, w * 0.72, 13, 42, 6]] },
  "bunk-bed": { w: 100, d: 210, h: 165, color: "#7fa8a0", make: (w, d, h, c) => [...[0, h - 60].flatMap(y => [["b", WOOD, 0, y + 24, 0, w, 10, d, 2], ["b", LINEN, 0, y + 33, 0, w - 8, 12, d - 10, 4], ["b", c, 0, y + 40, d * 0.13, w - 6, 9, d * 0.68, 4], ["b", WHITE, 0, y + 44, -d / 2 + 30, w * 0.7, 10, 38, 5]]), ...[[-1, -1], [1, -1], [-1, 1], [1, 1]].map(([x, z]) => ["b", WOOD, x * (w / 2 - 3), 0, z * (d / 2 - 3), 6, h, 6, 1]), ["b", WOOD, w / 2 - 2, h - 26, 0, 3, 8, d, 1]] },
  crib: { w: 70, d: 130, h: 90, color: WHITE, make: (w, d, h, c) => [["b", c, 0, 18, 0, w, 6, d, 1.5], ["b", LINEN, 0, 24, 0, w - 6, 10, d - 6, 4], ...[-1, 1].flatMap(s => [["b", c, 0, h - 5, s * (d / 2 - 2), w, 5, 4, 1.5], ["b", c, s * (w / 2 - 2), h - 5, 0, 4, 5, d, 1.5], ...Array.from({ length: 9 }, (_, i) => ["c", c, s * (w / 2 - 2), 0, -d / 2 + 4 + i * (d - 8) / 8, 2.4, h - 3, 2.4])])] },
  nightstand: { w: 45, d: 40, h: 50, color: WOOD, make: (w, d, h, c) => [["b", c, 0, 10, 0, w, h - 10, d - 2, 1.5], ...drawers(2, 1, w - 3, d - 2, h - 2, 12, tone(c, 10)), ...legs(w, d, 10, 1.6)] },
  wardrobe: { w: 180, d: 60, h: 215, color: WHITE, make: (w, d, h, c) => [["b", tone(c, -8), 0, 0, -1, w, h, d - 2, 1.5], ...doors(Math.max(2, Math.round(w / 50)), w - 2, d - 2, h - 1, 6, c)] },
  dresser: { w: 120, d: 48, h: 85, color: WOOD, make: (w, d, h, c) => [["b", c, 0, 8, -1, w, h - 8, d - 2, 1.5], ...drawers(3, w > 85 ? 2 : 1, w - 3, d - 2, h - 2, 10, tone(c, 10)), ...legs(w, d, 8, 2)] },
  sideboard: { w: 160, d: 42, h: 78, color: WOOD, make: (w, d, h, c) => [["b", c, 0, 14, -1, w, h - 14, d - 2, 1.5], ...doors(Math.max(2, Math.round(w / 45)), w - 3, d - 2, h - 2, 16, tone(c, 9)), ...legs(w, d, 14, 1.8)] },
  "tv-stand": { w: 160, d: 40, h: 48, color: WOOD, make: (w, d, h, c) => [["b", c, 0, 10, -1, w, h - 10, d - 2, 1.5], ...doors(Math.max(2, Math.round(w / 55)), w - 3, d - 2, h - 2, 12, tone(c, 9)), ...legs(w, d, 10, 1.8)] },
  bookshelf: { w: 80, d: 30, h: 190, color: WOOD, make: (w, d, h, c) => { const n = Math.max(2, Math.round(h / 36)), books = ["#b5533c", "#3f6b7a", "#d8a748", "#5a7a52", "#8a5a83", "#e4dccb"], out = [["b", tone(c, -10), 0, 0, -d / 2 + 1, w, h, 2, 0.4], ["b", c, -w / 2 + 1.2, 0, 0, 2.4, h, d, 0.5], ["b", c, w / 2 - 1.2, 0, 0, 2.4, h, d, 0.5]]; for (let i = 0; i <= n; i++) { const y = i * (h - 2.4) / n; out.push(["b", c, 0, y, 0, w - 2, 2.4, d, 0.4]); if (i < n) for (let x = -w / 2 + 6, k = i * 3; x < w / 2 - 8 - (i % 3) * w * 0.14; k++) { const thick = 3 + (k * 7) % 4; out.push(["b", books[(k * 5 + i) % 6], x + thick / 2, y + 2.4, -2, thick - 0.4, ((h / n) - 5) * (0.72 + ((k * 3) % 5) * 0.05), d * 0.62, 0.4]); x += thick; } } return out; } },
  shelf: { w: 90, d: 24, h: 4, lift: 145, color: WOOD, make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, d, 0.8]] },
  tv: { w: 125, d: 8, h: 72, flat: true, color: BLACK, make: (w, d, h, c) => [["b", BLACK, 0, 6, 0, w, h - 6, 4, 1], ["b", "#39424d", 0, 8, 2.1, w - 4, h - 10, 0.4, 0.1], ["b", BLACK, 0, 0, 0, w * 0.4, 1.5, 22, 0.6], ["b", BLACK, 0, 1, -1, 10, 7, 4, 0.6]] },
  rug: { w: 230, d: 160, h: 1.2, flat: true, color: "#d8c4a8", make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, d, 0.4], ["b", tone(c, -14), 0, 0.2, 0, w - 16, h, d - 16, 0.4], ["b", tone(c, 4), 0, 0.4, 0, w - 24, h, d - 24, 0.4]] },
  "floor-lamp": { w: 40, d: 40, h: 160, round: true, color: "#f5e2b8", make: (w, d, h, c) => [["c", BLACK, 0, 0, 0, 28, 2.5, 28], ["c", BLACK, 0, 2, 0, 2.6, h - 30, 2.6], ["c", c, 0, h - 32, 0, w, 32, d, "light"]] },
  "table-lamp": { w: 28, d: 28, h: 46, flat: true, color: "#f5e2b8", make: (w, d, h, c) => [["e", "#7a8f85", 0, 0, 0, 16, 24, 16], ["c", c, 0, h - 22, 0, w, 22, d, "light"]] },
  "ceiling-lamp": { w: 50, d: 50, h: 34, lift: 170, flat: true, color: "#f5e2b8", make: (w, d, h, c) => [["e", c, 0, 0, 0, w, h, d, "light"], ["c", BLACK, 0, h - 2, 0, 1.2, 60, 1.2]] },
  plant: { w: 50, d: 50, h: 130, round: true, color: "#4f7d4a", make: (w, d, h, c) => [["c", "#b9714c", 0, 0, 0, w * 0.62, h * 0.26, d * 0.62], ["c", DARK, 0, h * 0.22, 0, 3, h * 0.35, 3], ...Array.from({ length: 9 }, (_, i) => { const a = i * 2.4, r = w * (0.1 + (i % 3) * 0.07); return ["e", tone(c, (i % 4) * 5 - 8), Math.cos(a) * r, h * (0.36 + (i % 5) * 0.09), Math.sin(a) * r, w * 0.5, h * 0.24, w * 0.5]; })] },
  mirror: { w: 60, d: 5, h: 160, color: WOOD, make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, 4, 1.2], ["b", "#dfe8ec", 0, 4, 1, w - 8, h - 8, 3, 0.3]] },
  fireplace: { w: 130, d: 40, h: 110, color: "#ded6c9", make: (w, d, h, c) => [["b", c, 0, 0, 0, w - 6, h - 8, d - 4, 1.5], ["b", tone(c, 6), 0, h - 8, 0, w, 8, d, 2], ["b", BLACK, 0, 4, 2.5, w * 0.5, h * 0.55, d - 6, 1], ["e", "#f0933a", 0, 6, d / 2 - 8, w * 0.28, 22, 10, "light"]] },
  piano: { w: 150, d: 62, h: 122, color: "#2c2422", make: (w, d, h, c) => [["b", c, 0, 0, -d / 2 + 16, w, h, 32, 1.5], ["b", c, 0, 60, 4, w, 14, d - 8, 2], ["b", WHITE, 0, 73.5, 16, w - 18, 1.6, 15, 0.3], ["b", BLACK, 0, 75, 12, w - 20, 1, 8, 0.2]] },
  kitchen: { w: 240, d: 62, h: 91, color: "#dfe3dc", make: (w, d, h, c) => [["b", tone(c, -6), 0, 8, -1, w, h - 12, d - 3, 0.8], ["b", "#6a625b", 0, h - 4, 0, w, 4, d, 0.8], ["b", BLACK, 0, 0, -3, w - 4, 8, d - 10, 0.4], ...doors(Math.max(2, Math.round(w / 60)), w - 1, d - 3, h - 5, 9, c), ["b", METAL, -w * 0.26, h - 0.8, 0, 50, 1.2, 38, 3], ["b", BLACK, w * 0.24, h - 0.6, 0, 58, 1, 50, 1]] },
  island: { w: 180, d: 90, h: 91, color: "#dfe3dc", make: (w, d, h, c) => [["b", c, 0, 0, -8, w - 8, h - 4, d - 24, 1], ["b", "#6a625b", 0, h - 4, 0, w, 4, d, 1]] },
  fridge: { w: 60, d: 66, h: 185, color: "#d9dcde", make: (w, d, h, c) => [["b", c, 0, 2, 0, w, h - 2, d - 3, 2], ["b", tone(c, -20), 0, h * 0.36, d / 2 - 1.4, w - 1, 1, 1, 0.2], ["b", METAL, -w / 2 + 6, h * 0.42, d / 2, 2, 50, 3, 0.8]] },
  stove: { w: 60, d: 62, h: 91, color: "#e6e7e8", make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h - 1, d - 2, 1], ["b", BLACK, 0, h - 1, 0, w - 2, 1.4, d - 4, 0.6], ["b", BLACK, 0, 20, d / 2 - 0.8, w - 10, 38, 1.4, 1]] },
  "washing-machine": { w: 60, d: 60, h: 85, color: "#eceff0", make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, d - 2, 1.5], ["b", tone(c, -10), 0, h - 14, d / 2 - 1, w - 2, 12, 1.4, 0.4], ["b", "#6f8791", 0, 24, d / 2 - 0.8, 34, 34, 2.4, 16]] },
  bathtub: { w: 170, d: 75, h: 58, color: "#f7f8f8", make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, d, 8], ["b", "#cfe0e6", 0, h - 1, 0, w - 16, 1.6, d - 16, 8], ["b", METAL, -w / 2 + 8, h, 0, 4, 12, 4, 1]] },
  shower: { w: 90, d: 90, h: 205, color: GLASS, make: (w, d, h, c) => [["b", "#eef1f1", 0, 0, 0, w, 6, d, 2], ["b", c, w / 2 - 0.6, 6, 0, 1.2, h - 6, d, 0.2, "glass"], ["b", c, 0, 6, d / 2 - 0.6, w, h - 6, 1.2, 0.2, "glass"], ["c", METAL, -w / 2 + 8, 90, -d / 2 + 6, 2, 115, 2], ["c", METAL, -w / 2 + 14, 200, -d / 2 + 14, 20, 1.6, 20]] },
  toilet: { w: 38, d: 62, h: 80, color: "#f7f8f8", make: (w, d, h, c) => [["b", c, 0, 38, -d / 2 + 9, w, h - 38, 18, 3], ["e", c, 0, 2, 6, w * 0.7, 40, d * 0.66], ["b", c, 0, 36, 8, w - 2, 6, d - 18, 14]] },
  washbasin: { w: 70, d: 48, h: 85, color: "#f7f8f8", make: (w, d, h, c) => [["b", tone(WOOD, 20), 0, 28, -2, w - 4, h - 44, d - 6, 1.5], ["b", c, 0, h - 16, 0, w, 16, d, 4], ["b", "#d5e3e8", 0, h - 0.8, 3, w * 0.66, 1.4, d * 0.55, 8], ["b", METAL, 0, h, -d / 2 + 8, 3, 14, 3, 1]] },
  radiator: { w: 100, d: 12, h: 60, color: WHITE, make: (w, d, h, c) => Array.from({ length: Math.round(w / 9) }, (_, i) => ["b", c, -w / 2 + 4.5 + i * 9, 12, 0, 7.6, h - 12, d - 2, 2]) },
  box: { w: 60, d: 60, h: 60, color: "#b9b3a8", make: (w, d, h, c) => [["b", c, 0, 0, 0, w, h, d, 2]] },
};

if (typeof MORE === "object") Object.assign(PIECES, MORE);   // pieces of your own, from room.js

// ---------- 3. Where everything stands ----------
const SIT = ["chair", "office-chair", "stool", "bar-stool", "bench", "pouf"], LOOK = { down: 0, left: 90, up: 180, right: 270 }, unit = room => (room.units === "in" ? 2.54 : 1), num = (v, k) => (typeof v === "number" ? v * k : v);
/** The corners of the floor, clockwise from the top left. */
function outlineOf(room) {
  const { width: W, depth: D, cut } = room; if (!cut) return [[0, 0], [W, 0], [W, D], [0, D]];
  const w = cut.width, d = cut.depth; return { "top-left": [[w, 0], [W, 0], [W, D], [0, D], [0, d], [w, d]], "top-right": [[0, 0], [W - w, 0], [W - w, d], [W, d], [W, D], [0, D]], "bottom-right": [[0, 0], [W, 0], [W, D - d], [W - w, D - d], [W - w, D], [0, D]], "bottom-left": [[0, 0], [W, 0], [W, D], [w, D], [w, D - d], [0, D - d]] }[cut.corner];
}
/** The walls with name, start (their left or top end), direction, and the direction into the room. */
function wallsOf(room) {
  const p = outlineOf(room); return p.map(([x, y], i) => { const [ex, ey] = p[(i + 1) % p.length], length = Math.hypot(ex - x, ey - y), dx = (ex - x) / length, dy = (ey - y) / length, nx = -dy, ny = dx, edge = ny === 1 ? y === 0 : nx === -1 ? x === room.width : ny === -1 ? y === room.depth : x === 0, flip = dx < 0 || dy < 0;
    return { name: edge ? (ny === 1 ? "top" : nx === -1 ? "right" : ny === -1 ? "bottom" : "left") : dx ? "inner-h" : "inner-v", x: flip ? ex : x, y: flip ? ey : y, dx: Math.abs(dx), dy: Math.abs(dy), nx, ny, length, turn: ny === 1 ? 0 : nx === -1 ? 90 : ny === -1 ? 180 : 270 }; });
}
const wallNamed = (walls, name) => walls.find(w => w.name === name) || walls[0];
const rad = o => o.turn * Math.PI / 180, front = o => [-Math.sin(rad(o)), Math.cos(rad(o))], side = o => [Math.cos(rad(o)), Math.sin(rad(o))];
const cornersOf = o => { const { x, y, w, d } = o, [fx, fy] = front(o), [sx, sy] = side(o), spots = o.base.round ? Array.from({ length: 16 }, (_, i) => [Math.cos((i + 0.5) * Math.PI / 8) * 1.02, Math.sin((i + 0.5) * Math.PI / 8) * 1.02]) : [[-1, -1], [1, -1], [1, 1], [-1, 1]]; return spots.map(([a, b]) => [x + sx * a * w / 2 + fx * b * d / 2, y + sy * a * w / 2 + fy * b * d / 2]); };
const DEEP = 95;   // the seat of a corner sofa; the long part stands out from it on one side
const hullOf = o => { if (o.type !== "corner-sofa") return [cornersOf(o)]; const [fx, fy] = front(o), [sx, sy] = side(o), s = o.side === "left" ? -1 : 1, part = (a, b, w, d) => cornersOf({ ...o, x: o.x + sx * a + fx * b, y: o.y + sy * a + fy * b, w, d }); return [part(0, (DEEP - o.d) / 2, o.w, DEEP), part(s * (o.w - DEEP) / 2, 0, DEEP, o.d)]; };
/** Every piece with its middle, size, turn and outline, however it was described. What cannot be right gets a word in fault. */
function placed(room, layout) {
  const k = unit(room), walls = wallsOf(room), out = [], find = key => out.find(o => !o.of && (o.name === key || o.id === key || o.type === key));
  layout.items.forEach((raw, i) => {
    const base = PIECES[raw.type] || PIECES.box, one = { ...raw, index: i, id: raw.id || raw.type + "-" + i, name: raw.name || String(raw.type).replace(/-/g, " ").replace(/^./, c => c.toUpperCase()).replace(/^Tv/, "TV"), w: num(raw.w, k) || base.w, d: num(raw.d, k) || base.d, h: num(raw.h, k) || base.h, color: raw.color || base.color, base, lift: num(raw.lift, k) ?? base.lift ?? 0, fault: PIECES[raw.type] ? "" : 'there is no type "' + raw.type + '", it is drawn as a box' }, gap = raw.gap === undefined ? null : raw.gap * k, key = raw.before || raw.under || raw.on, o = key && find(key), wall = raw.wall && walls.find(w => w.name === raw.wall);
    if (typeof raw.faces === "string" && !(raw.faces in LOOK)) one.fault = '"' + raw.faces + '" is no direction. Use down, left, up, right or degrees';
    one.turn = typeof raw.faces === "number" ? raw.faces : LOOK[raw.faces] ?? (o ? o.turn + (raw.before && SIT.includes(raw.type) ? 180 : 0) : 0); one.x = room.width / 2; one.y = room.depth / 2;
    if (wall) { const along = raw.at === undefined ? (wall.length - one.w) / 2 : raw.at * k, off = (gap ?? (["shelf", "mirror", "radiator"].includes(one.type) ? 0 : 3)) + one.d / 2; one.turn = wall.turn; one.x = wall.x + wall.dx * (along + one.w / 2) + wall.nx * off; one.y = wall.y + wall.dy * (along + one.w / 2) + wall.ny * off; }
    else if (o && raw.before) { const [fx, fy] = front(o), [sx, sy] = side(o), long = o.type === "corner-sofa", deep = Math.abs(Math.cos((one.turn - o.turn) * Math.PI / 180)) > 0.7 ? one.d : one.w, off = (long ? DEEP - o.d / 2 : o.d / 2) + (gap ?? (SIT.includes(raw.type) ? -12 : 45)) + deep / 2, s = (raw.shift || 0) * k + (long ? (o.side === "left" ? 1 : -1) * DEEP / 2 : 0); one.x = o.x + fx * off + sx * s; one.y = o.y + fy * off + sy * s; one.ref = o; }
    else if (o) { const s = (raw.shift || 0) * k, [sx, sy] = side(o); one.x = o.x + sx * s; one.y = o.y + sy * s; one.ref = o; if (raw.on) one.lift = o.lift + o.h; }
    else if (raw.wall) one.fault = '"' + raw.wall + '" is no wall here. They are called ' + walls.map(w => w.name).join(", ");
    else if (key) one.fault = '"' + key + '" is not in this layout, or comes after it';
    else if (typeof raw.x === "number" && typeof raw.y === "number") { one.x = raw.x * k; one.y = raw.y * k; }
    else one.fault = "it does not say where it stands";
    out.push(one); if (raw.seats) out.push(...chairsAt(one, raw, k)); });
  for (const o of out) { o.hull = hullOf(o); o.corners = o.type === "corner-sofa" ? cornersOf(o) : o.hull[0]; } return out;
}
/** Chairs around a table: at a round one evenly, else the long sides first and then the ends. They go along when the table moves. */
function chairsAt(table, raw, k) {
  const base = PIECES.chair, w = num(raw.chair?.w, k) || 46, d = num(raw.chair?.d, k) || 50, n = Math.min(14, raw.seats), [fx, fy] = front(table), [sx, sy] = side(table), under = 18, spots = [];
  if (table.base.round) for (let i = 0; i < n; i++) { const a = (i / n) * Math.PI * 2 + (raw.seatsFrom || 0) * Math.PI / 180, f = Math.cos(a), s = Math.sin(a); spots.push([f * table.d / 2 + f * (d / 2 - under), s * table.w / 2 + s * (d / 2 - under), f, s]); }
  else { const long = Math.max(1, Math.floor(table.w / 58)), a = raw.wall ? Math.min(long, n) : Math.min(long, Math.ceil(n / 2)), b = raw.wall ? 0 : Math.min(long, n - a), row = (count, dir) => { for (let i = 0; i < count; i++) spots.push([dir * (table.d / 2 + d / 2 - under), ((i + 0.5) / count - 0.5) * table.w, dir, 0]); }; row(a, 1); row(b, -1); for (let i = 0; i < Math.min(2, n - a - b); i++) spots.push([0, (i ? 1 : -1) * (table.w / 2 + d / 2 - under), 0, i ? 1 : -1]); }
  return spots.map(([f, s, of, os], i) => { const ox = fx * of + sx * os, oy = fy * of + sy * os; return { type: "chair", base, index: table.index, of: table, id: table.id + "-chair-" + i, name: "Chair", w, d, h: 84, color: raw.chair?.color || base.color, lift: 0, x: table.x + fx * f + sx * s, y: table.y + fy * f + sy * s, turn: Math.atan2(ox, -oy) * 180 / Math.PI }; });
}

// ---------- 4. Does it work? Everything is measured, nothing is guessed ----------
const LOW = o => Boolean(o.base.flat) || o.type === "shelf" || o.lift > 60;   // one walks over it, or it stands on something or hangs
const WORK = ["desk", "vanity"], TABLES = ["dining-table", "round-table", ...WORK, "island", "kitchen", "coffee-table"], EAT = ["dining-table", "round-table"], DOORS = ["door", "opening", "sliding-door"];
const within = (p, x, y) => { let c = false; for (let i = 0, j = p.length - 1; i < p.length; j = i++) if (p[i][1] > y !== p[j][1] > y && x < (p[j][0] - p[i][0]) * (y - p[i][1]) / (p[j][1] - p[i][1]) + p[i][0]) c = !c; return c; };
const apart = (p, x, y) => { let best = Infinity; for (let i = 0; i < p.length; i++) { const [ax, ay] = p[i], [bx, by] = p[(i + 1) % p.length], l = (bx - ax) ** 2 + (by - ay) ** 2, t = Math.max(0, Math.min(1, l ? ((x - ax) * (bx - ax) + (y - ay) * (by - ay)) / l : 0)); best = Math.min(best, Math.hypot(x - ax - t * (bx - ax), y - ay - t * (by - ay))); } return best; };
/** Whether two convex outlines share more than a hair. */
const overlap = (a, b, slack = 1.5) => { for (const [p, q] of [[a, b], [b, a]]) for (let i = 0; i < p.length; i++) { const [x1, y1] = p[i], [x2, y2] = p[(i + 1) % p.length], l = Math.hypot(x2 - x1, y2 - y1) || 1, nx = (y2 - y1) / l, ny = (x1 - x2) / l, s = q.map(([x, y]) => (x - x1) * nx + (y - y1) * ny), t = p.map(([x, y]) => (x - x1) * nx + (y - y1) * ny); if (Math.min(...s) >= Math.max(...t) - slack || Math.max(...s) <= Math.min(...t) + slack) return false; } return true; };
const clash = (a, b) => a.hull.some(p => b.hull.some(q => overlap(p, q)));
/** The gap between two pieces. */
const between = (a, b) => Math.min(...a.hull.flatMap(p => b.hull.flatMap(q => [...p.map(c => apart(q, ...c)), ...q.map(c => apart(p, ...c))])));
/** How far a ray goes until it meets one of these outlines. */
const ray = (x, y, dx, dy, shapes) => { let best = Infinity; for (const p of shapes) for (let i = 0; i < p.length; i++) { const [ax, ay] = p[i], [bx, by] = p[(i + 1) % p.length], ex = bx - ax, ey = by - ay, den = dx * ey - dy * ex; if (Math.abs(den) < 1e-9) continue; const t = ((ax - x) * ey - (ay - y) * ex) / den, s = ((ax - x) * dy - (ay - y) * dx) / den; if (t > 0.01 && s >= 0 && s <= 1) best = Math.min(best, t); } return best; };
/** The free way in centimeters on one side of a piece: front, back, right, left (right and left as somebody sees them who stands before it). */
function free(o, where, all, floor, skip = () => false, stretch = 0, from = -0.43) {   // stretch: a free piece of the side this long is enough, as at a bathtub; from: only the side from here to its front end, as at a bed
  const [fx, fy] = front(o), [sx, sy] = side(o), f = where === "front" ? 1 : where === "back" ? -1 : 0, s = where === "right" ? 1 : where === "left" ? -1 : 0, nx = fx * f + sx * s, ny = fy * f + sy * s, half = f ? o.d / 2 : o.w / 2, wide = f ? o.w : o.d, ax = f ? sx : fx, ay = f ? sy : fy, shapes = all.filter(b => b !== o && !LOW(b) && !skip(b)).flatMap(b => b.hull), ways = [];
  for (let i = 0; i <= 10; i++) { const t = (from + (i / 10) * (0.43 - from)) * wide; ways.push(ray(o.x + ax * t + nx * (half - 0.5), o.y + ay * t + ny * (half - 0.5), nx, ny, [floor, ...shapes]) - 0.5); }
  const n = stretch ? Math.min(11, Math.ceil(stretch / (wide * (0.43 - from) / 10)) + 1) : 11; return Math.max(...ways.slice(0, 12 - n).map((_, i) => Math.min(...ways.slice(i, i + n))));
}
/** The table or desk that a chair belongs to: the one it was made for, or the one it looks at from close by. */
const tableOf = (o, all) => o.of || (SIT.includes(o.type) && all.find(t => TABLES.includes(t.type) && t.type !== "coffee-table" && between(o, t) < 30 && ((t.x - o.x) * front(o)[0] + (t.y - o.y) * front(o)[1]) / Math.hypot(t.x - o.x, t.y - o.y || 1) > 0.5)) || null;
/** The space that a door needs to open, or the first step behind a door that opens the other way. */
function swing(room, o, walls = wallsOf(room)) {
  const k = unit(room), wall = wallNamed(walls, o.wall), a = o.at * k, w = o.width * k, at = (s, n) => [wall.x + wall.dx * s + wall.nx * n, wall.y + wall.dy * s + wall.ny * n];
  if (o.opens === "out" || o.type !== "door") return [at(a, 0), at(a + w, 0), at(a + w, 60), at(a, 60)];
  const hinge = o.hinge === "end" ? a + w : a, way = o.hinge === "end" ? -1 : 1; return [at(hinge, 0), ...Array.from({ length: 9 }, (_, i) => { const t = i / 8 * Math.PI / 2; return at(hinge + way * Math.cos(t) * w, Math.sin(t) * w); })];
}
const inFan = (zone, box) => { const [h, ...arc] = zone; return arc.slice(1).some((p, i) => overlap([h, arc[i], p], box)); };
const onPlan = (x, y) => ["on the right", "at the bottom right", "at the bottom", "at the bottom left", "on the left", "at the top left", "at the top", "at the top right"][(Math.round(Math.atan2(y, x) / (Math.PI / 4)) + 8) % 8];
const NEED = { wardrobe: ["front", 90, "to open its doors and stand before it"], dresser: ["front", 80, "to pull out a drawer"], sideboard: ["front", 60, "to open its doors"], bookshelf: ["front", 60, "to reach the books"], kitchen: ["front", 100, "to open a door and pass"], stove: ["front", 100, "to open the oven"], fridge: ["front", 90, "to open it"], "washing-machine": ["front", 90, "to load it"], toilet: ["front", 55, "for the knees"], washbasin: ["front", 65, "to bend over it"], shower: ["front", 60, "to step out"], bathtub: ["front", 60, "to step out", 70], piano: ["front", 90, "for the bench"], fireplace: ["front", 100, "to keep things away from the heat"], crib: ["left", 60, "to lift the child"] };
function check(room, layout, all = placed(room, layout)) {
  const k = unit(room), walls = wallsOf(room), floor = outlineOf(room), say = [], add = (level, text, ...items) => { if (!say.some(s => s.text === text)) say.push({ level, text, items: items.map(o => (o.of || o).id) }); }, solid = all.filter(o => !LOW(o)), fmt = v => size(v, room), openings = room.openings || [], way = walk(room, all, walls, floor), slim = walk(room, all, walls, floor, 19);   // slim: somebody who goes sideways
  for (const o of all) if (o.fault) add("bad", o.name + ": " + o.fault + ".", o);
  for (const o of openings) if (!walls.some(w => w.name === o.wall)) add("bad", "The " + o.type + ' is in a wall "' + o.wall + '" that does not exist. They are called ' + walls.map(w => w.name).join(", ") + "."); else if ((o.at + o.width) * k > wallNamed(walls, o.wall).length + 1) add("bad", "The " + o.type + ' goes beyond the end of the wall "' + o.wall + '".');
  for (const o of all) if (o.corners.some(([x, y]) => !within(floor, x, y) && apart(floor, x, y) > 1.5)) add("bad", o.of ? o.of.name + ": the chair " + onPlan(o.x - o.of.x, o.y - o.of.y) + " does not fit into the room." : o.name + " does not fit: it goes through the wall.", o);
  for (let i = 0; i < solid.length; i++) for (let j = i + 1; j < solid.length; j++) { const a = solid[i], b = solid[j]; if (tableOf(a, all) === b || tableOf(b, all) === a || (a.of && a.of === b.of) || a.fault || b.fault || !clash(a, b)) continue; const who = o => (o.of ? "a chair of " + o.of.name : o.name); add("bad", who(a).replace(/^a/, "A") + " and " + who(b) + " stand in the same place.", a, b); }
  for (const o of openings.filter(o => DOORS.includes(o.type))) { const zone = swing(room, o, walls), fan = o.type === "door" && o.opens !== "out"; for (const b of solid.filter(b => !(SIT.includes(b.type) && !fan) && b.hull.some(p => (fan ? inFan(zone, p) : overlap(zone, p))))) add("bad", fan ? "The door hits: " + (b.of || b).name + (b.of ? ", a chair" : "") + "." : (b.of || b).name + " stands in the doorway.", b); }
  for (const o of openings.filter(o => o.type === "closet")) { const w = wallNamed(walls, o.wall); for (const b of solid.filter(b => !SIT.includes(b.type))) { let has = Infinity; for (let i = 0; i <= 10; i++) { const s = (o.at + o.width * (0.03 + i * 0.094)) * k; has = Math.min(has, ray(w.x + w.dx * s, w.y + w.dy * s, w.nx, w.ny, b.hull)); } if (has < 58) add(has < 40 ? "bad" : "note", b.name + " leaves " + fmt(has) + " in front of the closet, it needs " + fmt(60) + ".", b); } }
  for (const o of openings.filter(o => o.type === "window")) { const w = wallNamed(walls, o.wall), a = o.at * k, b = a + o.width * k, zone = [[a, 0], [b, 0], [b, 12], [a, 12]].map(([s, n]) => [w.x + w.dx * s + w.nx * n, w.y + w.dy * s + w.ny * n]);
    for (const p of solid) if (p.h > (o.sill ?? 90) * k + 5 && p.hull.some(q => overlap(zone, q))) add("note", (p.of || p).name + " stands before the window.", p);
    for (const tv of all.filter(p => p.type === "tv")) { const s = (tv.x - w.x) * w.dx + (tv.y - w.y) * w.dy, n = (tv.x - w.x) * w.nx + (tv.y - w.y) * w.ny, [fx, fy] = front(tv), to = fx * w.nx + fy * w.ny; if (n < 70 && s > a - 20 && s < b + 20) add("note", tv.name + " stands before the window: by day one sees the light and not the picture.", tv); else if (to < -0.8) { const hit = s - (fx * w.dx + fy * w.dy) / to * n; if (hit > a - 30 && hit < b + 30) add("note", "The window lies opposite " + tv.name + " and mirrors in it by day. A curtain helps, a wall at the side of the window is better.", tv); } } }
  for (const o of solid.filter(o => !o.fault)) {
    const need = NEED[o.type]; if (need) { const has = o.type === "crib" ? Math.max(free(o, "left", all, floor), free(o, "right", all, floor)) : free(o, need[0], all, floor, b => SIT.includes(b.type), need[3]), want = o.type === "wardrobe" && o.sliding ? 60 : need[1]; if (has < want - 2) add(has < want * 0.7 ? "bad" : "note", o.name + ": " + fmt(has) + " free " + (o.type === "crib" ? "beside it" : "in front") + ", it needs " + fmt(want) + " " + need[2] + ".", o); }
    if (o.type === "bed-double" || o.type === "bed-single") {   // from the middle of the bed to its foot: what stands beside the pillows is in nobody's way
      const [sx, sy] = side(o), [fx, fy] = front(o), sides = [["left", -1], ["right", 1]].map(([w, n]) => ({ has: free(o, w, all, floor, () => false, 0, -0.05), n, word: onPlan(sx * n, sy * n) })), best = Math.max(...sides.map(q => q.has)), least = sides.reduce((a, b) => (a.has < b.has ? a : b));
      if (best < 58) add("bad", o.name + ": only " + fmt(best) + " beside it. " + fmt(60) + " on one side is the least.", o); else if (o.type === "bed-double" && least.has < 58) add("note", least.has < 30 ? o.name + ": " + fmt(Math.max(0, least.has)) + " beside it " + least.word + ", so one of the two has to climb over the other." : o.name + ": " + fmt(least.has) + " beside it " + least.word + ". One gets through sideways, " + fmt(60) + " is comfortable.", o);
      if (o.type === "bed-double" && slim) for (const q of sides) if (q.has >= 38 && ![0, 0.12, 0.24, 0.36].some(t => slim.near(o.x + sx * q.n * (o.w / 2 + Math.min(30, q.has / 2)) + fx * t * o.d, o.y + sy * q.n * (o.w / 2 + Math.min(30, q.has / 2)) + fy * t * o.d, 14))) add("note", o.name + ": nobody gets to its side " + q.word + ", the way there is closed.", o); }
    if (WORK.includes(o.type)) { const has = free(o, "front", all, floor, b => tableOf(b, all) === o); if (has < 78) add(has < 60 ? "bad" : "note", o.name + ": " + fmt(has) + " for the chair, " + fmt(80) + " is the least to sit down and get up.", o); }
    if (EAT.includes(o.type)) {   // behind each chair, measured from the edge of the table
      const seats = all.filter(b => tableOf(b, all) === o), others = all.filter(b => b !== o && !seats.includes(b) && !LOW(b)).flatMap(b => b.hull); let worst = null;
      for (const c of seats) { const [fx, fy] = front(c), [sx, sy] = side(c); for (const t of [-18, 0, 18]) { const x = c.x + sx * t, y = c.y + sy * t, has = ray(x, y, fx, fy, o.hull) + ray(x, y, -fx, -fy, [floor, ...others]); if (has < 1e6 && (!worst || has < worst[0])) worst = [has, onPlan(-fx, -fy)]; } }
      if (!seats.length) add("note", "Nobody can sit at " + o.name + " yet: seats: 4 puts chairs around it.", o); else if (worst && worst[0] < 73) add(worst[0] < 56 ? "bad" : "note", o.name + ": " + fmt(worst[0]) + " from its edge to what stands behind the chair " + worst[1] + ". " + fmt(75) + " is the least to sit down, " + fmt(110) + " lets somebody pass.", o); }
    if (o.type === "sofa" || o.type === "corner-sofa") { const table = all.find(b => b.type === "coffee-table"); if (table) { const has = between(o, table); if (has < 33) add("note", fmt(has) + " between " + o.name + " and " + table.name + ": tight for the knees, " + fmt(40) + " to " + fmt(45) + " is good.", table); else if (has > 62 && has < 200 && o.type === "sofa") add("note", table.name + " is " + fmt(has) + " away from " + o.name + ", too far for a cup. " + fmt(40) + " to " + fmt(45) + " is good.", table); }
      const tv = all.find(b => b.type === "tv"); if (tv) { const away = Math.hypot(tv.x - o.x, tv.y - o.y) - o.d * 0.2, inch = tv.w / 0.8716 / 2.54, near = inch * 2.54 * 1.2, far = inch * 2.54 * 2.5, [fx, fy] = front(o), look = ((tv.x - o.x) * fx + (tv.y - o.y) * fy) / Math.hypot(tv.x - o.x, tv.y - o.y); if (away < near - 3) add("note", "The eyes are " + fmt(away) + " from " + tv.name + ". For " + Math.round(inch) + " inches " + fmt(near) + " or more is comfortable.", tv); if (away > far + 3) add("note", tv.name + " is " + fmt(away) + " away, small for " + Math.round(inch) + " inches. Up to " + fmt(far) + " is good.", tv); if (look < 0.75) add("note", "From " + o.name + " one has to turn the head to see " + tv.name + ".", tv, o); } }
  }
  if (!way) add("bad", "The way into the room is blocked right behind the door."); else { for (const o of way.lost) add("bad", o.of ? o.of.name + ": the chair " + onPlan(o.x - o.of.x, o.y - o.of.y) + " cannot be reached, the way there is narrower than " + fmt(60) + "." : "No " + fmt(60) + " wide way from the door to: " + o.name + ".", o); if (way.doors) add("bad", "No " + fmt(60) + " wide way from one door to the other."); for (const o of way.windows) { const w = wallNamed(walls, o.wall), zone = [[0, 0], [1, 0], [1, 55], [0, 55]].map(([t, n]) => { const s = (o.at + t * o.width) * k; return [w.x + w.dx * s + w.nx * n, w.y + w.dy * s + w.ny * n]; }), over = [...new Set(solid.filter(b => !SIT.includes(b.type) && b.hull.some(p => overlap(zone, p))).map(b => b.name))]; if (say.some(q => over.some(name => q.text === (name + " stands before the window.")))) continue; add("note", over.length ? "One reaches the window only over " + over.join(" and ") + ", to open it or to draw the curtain." : "The way to the window is narrower than " + fmt(60) + "."); } if (way.closets) add("bad", "No " + fmt(60) + " wide way from the door to the closet."); }
  return say.sort((a, b) => (a.level === "bad" ? 0 : 1) - (b.level === "bad" ? 0 : 1));
}
/** Somebody 60 cm wide walks through the room on a fine grid, beginning behind the first door. Gives back what cannot be reached; null when not even the first step is free. */
function walk(room, all, walls = wallsOf(room), floor = outlineOf(room), R = 29) {
  const k = unit(room), STEP = 5, nx = Math.ceil(room.width / STEP), ny = Math.ceil(room.depth / STEP), block = all.filter(o => !LOW(o) && !(SIT.includes(o.type) && (o.type === "office-chair" || WORK.includes(tableOf(o, all)?.type)))), hulls = block.flatMap(o => o.hull), ok = new Uint8Array((nx + 1) * (ny + 1)), at = (i, j) => j * (nx + 1) + i;
  for (let j = 0; j <= ny; j++) for (let i = 0; i <= nx; i++) { const x = i * STEP, y = j * STEP; if (within(floor, x, y) && apart(floor, x, y) >= R && hulls.every(p => !within(p, x, y) && apart(p, x, y) >= R)) ok[at(i, j)] = 1; }
  const spot = (o, n) => { const w = wallNamed(walls, o.wall), s = (o.at + o.width / 2) * k; return [w.x + w.dx * s + w.nx * n, w.y + w.dy * s + w.ny * n]; }, openings = room.openings || [], doors = openings.filter(o => DOORS.includes(o.type)), seen = new Uint8Array(ok.length), line = [], [x0, y0] = doors.length ? spot(doors[0], 40) : [room.width / 2, room.depth / 2], first = doors.length ? 28 : 80;
  for (let j = 0; j <= ny; j++) for (let i = 0; i <= nx; i++) if (ok[at(i, j)] && Math.hypot(i * STEP - x0, j * STEP - y0) < first) { seen[at(i, j)] = 1; line.push([i, j]); }
  if (!line.length) return null;
  while (line.length) { const [i, j] = line.pop(); for (const [a, b] of [[1, 0], [-1, 0], [0, 1], [0, -1]]) { const p = i + a, q = j + b; if (p >= 0 && q >= 0 && p <= nx && q <= ny && ok[at(p, q)] && !seen[at(p, q)]) { seen[at(p, q)] = 1; line.push([p, q]); } } }
  const near = (x, y, r) => { for (let j = Math.max(0, Math.floor((y - r) / STEP)); j <= Math.min(ny, Math.ceil((y + r) / STEP)); j++) for (let i = Math.max(0, Math.floor((x - r) / STEP)); i <= Math.min(nx, Math.ceil((x + r) / STEP)); i++) if (seen[at(i, j)] && Math.hypot(i * STEP - x, j * STEP - y) <= r) return true; return false; };
  const USE = { "bed-double": "rl", "bed-single": "rl", "bunk-bed": "rl", crib: "rl", sofa: "f", "corner-sofa": "f", armchair: "frl", desk: "f", vanity: "f", wardrobe: "f", dresser: "f", sideboard: "f", bookshelf: "f", kitchen: "f", fridge: "f", stove: "f", toilet: "f", washbasin: "f", shower: "f", bathtub: "f", "washing-machine": "f", piano: "f" };
  const lost = block.filter(o => !o.fault && (USE[o.type] || o.of)).filter(o => { if (o.of) return !near(o.x, o.y, 66); const [fx, fy] = front(o), [sx, sy] = side(o); return ![...USE[o.type]].some(w => { const f = w === "f" ? 1 : 0, s = w === "r" ? 1 : w === "l" ? -1 : 0, wide = f ? o.w : o.d, half = (f ? o.d : o.w) / 2; return [-0.35, -0.15, 0, 0.15, 0.35].some(t => near(o.x + (fx * f + sx * s) * (half + 38) + (f ? sx : fx) * t * wide, o.y + (fy * f + sy * s) * (half + 38) + (f ? sy : fy) * t * wide, 22)); }); });
  const misses = (o, n, r) => ![-0.35, 0, 0.35].some(t => { const w = wallNamed(walls, o.wall), [x, y] = spot(o, n); return near(x + w.dx * t * o.width * k, y + w.dy * t * o.width * k, r); });
  return { lost, near, doors: doors.slice(1).some(o => !near(...spot(o, 40), 30)), windows: openings.filter(o => o.type === "window" && misses(o, 50, 48)), closets: openings.some(o => o.type === "closet" && misses(o, 45, 30)) };
}
/** A length as people say it: centimeters, or feet and inches. */
const size = (cm, room) => { if (room.units !== "in") return Math.round(cm) + " cm"; const inch = Math.round(cm / 2.54); return inch >= 24 ? Math.floor(inch / 12) + "'" + (inch % 12 ? " " + (inch % 12) + '"' : "") : inch + '"'; };
/** The room in centimeters, whatever units it was written in. */
const metric = room => { const k = unit(room); return k === 1 ? room : { ...room, width: room.width * k, depth: room.depth * k, height: room.height * k, cut: room.cut && { ...room.cut, width: room.cut.width * k, depth: room.cut.depth * k } }; };
// ---------- 5. The page: layouts, plan, 3D, what was checked ----------
const pick = q => document.querySelector(q), NS = pick("#pen").namespaceURI, room = metric(ROOM), WALL = 12, copy = v => JSON.parse(JSON.stringify(v)), pale = hex => { const n = parseInt(hex.slice(1), 16); return "#" + [n >> 16, (n >> 8) & 255, n & 255].map(v => Math.round(v * 0.34 + 250 * 0.66).toString(16).padStart(2, "0")).join(""); };
const state = { layout: 0, view: "plan", chosen: null, items: LAYOUTS.map(l => copy(l.items)) };
const now = () => ({ ...LAYOUTS[state.layout], items: state.items[state.layout] });
let all = [], say = [], stage = null; const shapes = new Map();   // shapes: the drawing of each piece on the plan
function el(name, attrs = {}, ...kids) { const svg = ["svg", "g", "rect", "ellipse", "path", "line", "text", "polygon"].includes(name), e = svg ? document.createElementNS(NS, name) : document.createElement(name); for (const [k, v] of Object.entries(attrs)) if (k.startsWith("on")) e.addEventListener(k.slice(2), v); else if (v !== null && v !== undefined && v !== false) e.setAttribute(k, v === true ? "" : v); e.append(...kids.filter(x => x !== null && x !== undefined)); return e; }

function update() {
  all = placed(room, now()); say = check(room, now(), all); drawPlan(); drawWords(); if (stage) stage.furnish(all);
}
function drawWords() {
  pick("#layouts").replaceChildren(...(LAYOUTS.length > 1 ? LAYOUTS.map((l, i) => el("button", { type: "button", "aria-pressed": String(i === state.layout), onclick: () => { state.layout = i; state.chosen = null; update(); } }, l.name)) : []));
  pick("#why").textContent = now().why || ""; const bad = say.filter(s => s.level === "bad").length;
  pick("#verdict").textContent = say.length ? (bad ? bad + " " + (bad === 1 ? "thing does" : "things do") + " not work yet" : "It works. Worth a thought:") : "Everything fits: doors open, drawers pull out, every place can be reached.";
  pick("#verdict").dataset.level = bad ? "bad" : say.length ? "note" : "good";
  pick("#say").replaceChildren(...say.map(s => el("li", { "data-level": s.level }, el("button", { type: "button", onclick: () => { state.chosen = s.items[0] || null; drawPlan(); drawWords(); } }, s.text))));
  const o = all.find(p => p.id === state.chosen), box = pick("#piece"); box.hidden = !o; if (!o) return;
  const f = outlineOf(room), sides = LOW(o) ? [] : ["front", "left", "right", "back"].map(w => [w, free(o, w, all, f)]);
  box.replaceChildren(el("strong", {}, o.name), el("span", {}, size(o.w, room) + " wide, " + size(o.d, room) + " deep, " + size(o.h, room) + " high"), ...(sides.length ? [el("span", {}, "Free: " + sides.map(([w, v]) => w + " " + size(Math.max(0, v), room)).join(", "))] : []),
    el("div", { class: "row" }, el("button", { type: "button", onclick: () => turn(o, 45) }, "Turn"), ...(EAT.includes(o.type) ? [["Fewer chairs", -1], ["More chairs", 1]].map(([text, by]) => el("button", { type: "button", onclick: () => { const raw = now().items[o.index]; raw.seats = Math.max(0, Math.min(12, (raw.seats || 0) + by)); update(); } }, text)) : []), el("button", { type: "button", onclick: () => { for (const p of all) if (p.ref === o) loosen(p, p.x, p.y); state.items[state.layout] = now().items.filter((_, i) => i !== o.index); state.chosen = null; update(); } }, "Take away")));
}
/** Gives a piece its own place, whatever it was described by before. */
function loosen(o, x, y, faces = o.turn) { const raw = now().items[o.index], k = unit(room); for (const key of ["wall", "at", "before", "under", "on", "gap", "shift"]) delete raw[key]; Object.assign(raw, { x: Math.round(x / k), y: Math.round(y / k), faces: Math.round(faces) }); if (o.lift) raw.lift = o.lift / k; raw.id = o.id; }
function turn(o, by) { loosen(o, o.x, o.y, (o.turn + by) % 360); update(); }
/** What goes along when a piece is moved: its chairs, and what stands before, under or on it. */
const follows = o => all.filter(p => { for (let q = p; q; q = q.of || q.ref) if (q === o) return true; return false; });
function dropAt(o, x, y) {   // close to a wall a piece takes its place at it
  for (const w of wallsOf(room)) { const along = (x - w.x) * w.dx + (y - w.y) * w.dy, off = (x - w.x) * w.nx + (y - w.y) * w.ny; if (["sofa", "corner-sofa", "bed-double", "bed-single", "bunk-bed", "wardrobe", "dresser", "sideboard", "tv-stand", "bookshelf", "desk", "nightstand", "kitchen", "fridge", "stove", "piano", "mirror", "radiator", "fireplace", "toilet", "washbasin", "washing-machine"].includes(o.type) && along > 0 && along < w.length && off < o.d / 2 + 14) return loosen(o, x - w.nx * (off - o.d / 2 - 3), y - w.ny * (off - o.d / 2 - 3), w.turn); }
  loosen(o, Math.round(x / 5) * 5, Math.round(y / 5) * 5);
}
function drawPlan() {
  const { width: W, depth: D } = room, M = 62, floor = outlineOf(room), points = floor.map(p => p.join(",")).join(" "), level = id => say.find(s => s.items.includes(id))?.level, svg = el("svg", { viewBox: (-M) + " " + (-M) + " " + (W + M * 2) + " " + (D + M * 2), role: "group", "aria-label": "Plan of the " + room.title + ", seen from above" });
  svg.append(el("polygon", { points, fill: "none", stroke: "#3d3a36", "stroke-width": WALL * 2, "stroke-linejoin": "miter" }), el("polygon", { points, fill: pale(room.floor) }));
  // a line every meter (every 4 feet), only where there is floor
  const every = room.units === "in" ? 121.92 : 100, run = (from, to, at) => { let a = null, b = null; for (let t = from + 1; t < to; t += 2) if (within(floor, ...at(t))) { a ??= t - 1; b = t + 1; } return [a, b]; };
  for (let x = every; x < W - 5; x += every) { const [y1, y2] = run(0, D, t => [x, t]); if (y1 !== null) svg.append(el("line", { x1: x, y1, x2: x, y2, class: "grid" })); } for (let y = every; y < D - 5; y += every) { const [x1, x2] = run(0, W, t => [t, y]); if (x1 !== null) svg.append(el("line", { x1, y1: y, x2, y2: y, class: "grid" })); }
  const k = unit(room);
  for (const o of room.openings || []) { const w = wallNamed(wallsOf(room), o.wall), a = o.at * k, b = a + o.width * k, at = (s, n) => [w.x + w.dx * s + w.nx * n, w.y + w.dy * s + w.ny * n], quad = (n0, n1) => [at(a, n0), at(b, n0), at(b, n1), at(a, n1)].map(p => p.join(",")).join(" ");
    if (o.type === "closet") { const mid = at((a + b) / 2, -WALL - 9); svg.append(el("polygon", { points: quad(-WALL - 24, 0), fill: "#efe9dd", stroke: "#3d3a36", "stroke-width": 2 }), ...[[a, (a + b) / 2 + 4, -2], [(a + b) / 2 - 4, b, -7]].map(([s, t, n]) => { const [p, q] = [at(s, n), at(t, n)]; return el("line", { x1: p[0], y1: p[1], x2: q[0], y2: q[1], stroke: "#8a6f52", "stroke-width": 3 }); }), el("text", { x: mid[0], y: mid[1] + 4, "font-size": 11, class: "name", transform: w.dy ? "rotate(-90 " + mid[0] + " " + mid[1] + ")" : null }, o.name || "Closet")); continue; }
    svg.append(el("polygon", { points: quad(-WALL - 1, 1), fill: o.type === "window" ? "#dcebf2" : "#f7f4ee" })); if (o.type === "window") svg.append(...[-WALL, -WALL / 2, 0].map(n => { const [p, q] = [at(a, n), at(b, n)]; return el("line", { x1: p[0], y1: p[1], x2: q[0], y2: q[1], stroke: "#5b7f92", "stroke-width": 1.6 }); }));
    else if (o.type === "door") { const out = o.opens === "out", h = o.hinge === "end" ? b : a, e = o.hinge === "end" ? a : b, s = out ? -1 : 1, base = out ? -WALL : 0, p = at(h, base), t = at(h, base + s * (b - a)), q = at(e, base), r = b - a, flip = (o.hinge === "end") !== (w.nx * w.dy - w.ny * w.dx > 0) !== out ? 1 : 0; svg.append(el("path", { d: "M" + t.join(" ") + "A" + r + " " + r + " 0 0 " + flip + " " + q.join(" "), class: "arc" }), el("line", { x1: p[0], y1: p[1], x2: t[0], y2: t[1], stroke: "#3d3a36", "stroke-width": 3 })); } }
  const high = o => (o.type === "rug" ? -1 : SIT.includes(o.type) ? 30 : o.lift + o.h), order = [...all].sort((a, b) => high(a) - high(b)); shapes.clear();
  for (const o of order) { const main = o.of || o; const parts = o.base.make(o.w, o.d, o.h, o.color, o).filter(p => p[5] * p[7] > 6).sort((a, b) => a[3] + a[6] - b[3] - b[6]), g = el("g", { transform: "translate(" + o.x + " " + o.y + ") rotate(" + o.turn + ")", class: "piece" + (o.lift > 60 && o.type !== "shelf" ? " above" : ""), ...(o.of ? { "aria-hidden": "true" } : { "data-level": level(o.id) || "", "aria-pressed": String(o.id === state.chosen), tabindex: 0, role: "button", "aria-label": o.name + ", " + size(o.w, room) + " by " + size(o.d, room) }), onpointerdown: e => grab(e, main, svg), onkeydown: e => keys(e, main) }); shapes.set(o, g);
    for (const [shape, color, x, , z, w, , d, r] of parts) g.append(shape === "b" ? el("rect", { x: x - w / 2, y: z - d / 2, width: w, height: d, rx: Math.min(typeof r === "number" ? r : 1, w / 2, d / 2), fill: color, "fill-opacity": o.type === "shower" && color === GLASS ? 0.35 : 1 }) : el("ellipse", { cx: x, cy: z, rx: w / 2, ry: d / 2, fill: color }));
    g.append(el("rect", { x: -o.w / 2 - 1, y: -o.d / 2 - 1, width: o.w + 2, height: o.d + 2, rx: 3, class: "ring" })); svg.append(g); }
  for (const o of order) if ((o.w * o.d > 1900 && o.type !== "rug" && !o.base.flat && !o.of) || o.id === state.chosen) { const flat = Math.abs(Math.cos(rad(o))) > 0.7, wide = flat ? o.w : o.d, high = flat ? o.d : o.w, up = high > wide * 1.25, long = up ? high : wide, thin = up ? wide : high, two = thin > 34, big = Math.min(14, Math.max(8, Math.min(long / Math.max(6, o.name.length) * 1.5, thin * (two ? 0.3 : 0.44)))), mark = el("g", { transform: "translate(" + o.x + " " + o.y + ")" + (up ? " rotate(-90)" : "") }, el("text", { y: two ? -big * 0.12 : big * 0.35, "font-size": big, class: "name" }, o.name)); if (two) mark.append(el("text", { y: big * 0.86, "font-size": big * 0.8, class: "name" }, size(o.w, room).replace(" cm", "") + " × " + size(o.d, room))); svg.append(mark); }
  const c = all.find(o => o.id === state.chosen); if (c && !LOW(c)) for (const w of ["front", "back", "left", "right"]) { const v = free(c, w, all, floor); if (v < 8 || v > 900) continue; const [fx, fy] = front(c), [sx, sy] = side(c), f = w === "front" ? 1 : w === "back" ? -1 : 0, s = w === "right" ? 1 : w === "left" ? -1 : 0, h = (f ? c.d : c.w) / 2, nx = fx * f + sx * s, ny = fy * f + sy * s, x1 = c.x + nx * h, y1 = c.y + ny * h; svg.append(el("line", { x1, y1, x2: x1 + nx * v, y2: y1 + ny * v, class: "way" }), el("text", { x: x1 + nx * v / 2, y: y1 + ny * v / 2 + 4, "font-size": 11, class: "far" }, size(v, room))); }
  const mark = (x1, y1, x2, y2, text, turned) => [el("line", { x1, y1, x2, y2, class: "dim" }), el("text", { x: (x1 + x2) / 2, y: (y1 + y2) / 2, "font-size": 13, class: "far", transform: turned ? "rotate(-90 " + ((x1 + x2) / 2) + " " + ((y1 + y2) / 2) + ")" : null, dy: -5 }, text)];
  const out = wall => ((room.openings || []).some(o => o.type === "closet" && o.wall === wall) ? -46 : -32); svg.append(...mark(0, out("top"), W, out("top"), size(W, room)), ...mark(out("left"), 0, out("left"), D, size(D, room), true)); pick("#plan").replaceChildren(svg);
}
function grab(e, o, svg) {
  if (state.chosen !== o.id) { state.chosen = o.id; drawWords(); } const along = follows(o); e.preventDefault(); const inv = svg.getScreenCTM().inverse(), at = v => new DOMPoint(v.clientX, v.clientY).matrixTransform(inv), from = at(e), dx = o.x - from.x, dy = o.y - from.y; let moved = false;
  const move = v => { const p = at(v); if (!moved && Math.hypot(p.x - from.x, p.y - from.y) < 4) return; moved = true; for (const q of along) shapes.get(q)?.setAttribute("transform", "translate(" + (q.x + p.x + dx - o.x) + " " + (q.y + p.y + dy - o.y) + ") rotate(" + q.turn + ")"); }, up = v => { removeEventListener("pointermove", move); removeEventListener("pointerup", up); removeEventListener("pointercancel", up); if (moved) { const p = at(v); dropAt(o, p.x + dx, p.y + dy); update(); } else drawPlan(); hold(); };
  addEventListener("pointermove", move); addEventListener("pointerup", up); addEventListener("pointercancel", up);
}
function keys(e, o) { const by = { ArrowLeft: [-5, 0], ArrowRight: [5, 0], ArrowUp: [0, -5], ArrowDown: [0, 5] }[e.key]; if (by) { e.preventDefault(); state.chosen = o.id; loosen(o, o.x + by[0], o.y + by[1]); } else if (e.key === "r" || e.key === "R") { e.preventDefault(); state.chosen = o.id; loosen(o, o.x, o.y, (o.turn + 45) % 360); } else if (e.key === "Enter" || e.key === " ") { e.preventDefault(); state.chosen = o.id; } else return; update(); hold(); }
/** The plan is drawn anew after each change; the keys go on with the same piece. */
function hold() { document.querySelector('.piece[aria-pressed="true"]')?.focus({ preventScroll: true }); }

async function show(view) {
  state.view = view; for (const b of document.querySelectorAll("#views button")) b.setAttribute("aria-pressed", String(b.dataset.view === view)); pick("#plan").hidden = view !== "plan"; pick("#space").hidden = view === "plan"; pick("#steps").hidden = view !== "walk"; pick("#hint").textContent = { plan: "Drag a piece to move it, tap it to measure. The check follows at once.", space: "Drag to turn the room, scroll or pinch to come closer.", walk: "Drag to look around. Walk with the arrow keys or the two buttons." }[view];
  if (view === "plan") return; if (!stage) { try { stage = await openStage(pick("#space")); } catch (e) { pick("#hint").textContent = "The 3D view could not be loaded here. The plan has everything."; pick("#space").hidden = true; pick("#plan").hidden = false; return; } stage.furnish(all); } stage.look(view);
}

// ---------- 6. The same pieces in space ----------
async function openStage(host) {
  const THREE = await import("three"), { OrbitControls } = await import("three/addons/controls/OrbitControls.js"), { RoundedBoxGeometry } = await import("three/addons/geometries/RoundedBoxGeometry.js"), { RoomEnvironment } = await import("three/addons/environments/RoomEnvironment.js");
  const renderer = new THREE.WebGLRenderer({ antialias: true, preserveDrawingBuffer: true }), scene = new THREE.Scene(), W = room.width / 100, D = room.depth / 100, H = room.height / 100, middle = new THREE.Vector3(W / 2, 0.55, D / 2);
  renderer.toneMapping = THREE.NeutralToneMapping; renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFShadowMap; host.replaceChildren(renderer.domElement); scene.background = new THREE.Color("#e9e4da");
  const pm = new THREE.PMREMGenerator(renderer); scene.environment = pm.fromScene(new RoomEnvironment(), 0.04).texture; scene.environmentIntensity = 0.5; pm.dispose();
  const window0 = (room.openings || []).find(o => o.type === "window"), wall0 = window0 && wallNamed(wallsOf(room), window0.wall), sun = new THREE.DirectionalLight("#fff6ea", 1.7), from = wall0 ? [-wall0.nx, -wall0.ny] : [0.4, -0.7];
  sun.position.set(W / 2 + from[0] * 5 + 1.6, 6.5, D / 2 + from[1] * 5 + 1.2); sun.target.position.copy(middle); sun.castShadow = true; sun.shadow.mapSize.set(2048, 2048); const far = Math.max(W, D) * 0.8; Object.assign(sun.shadow.camera, { left: -far, right: far, top: far, bottom: -far, near: 0.5, far: 18 }); sun.shadow.bias = -0.0004; sun.shadow.normalBias = 0.02; sun.shadow.radius = 5; scene.add(sun, sun.target, new THREE.HemisphereLight("#ffffff", "#d9d2c8", 0.7));
  const paint = new Map(), stuff = (color, kind = "") => { const key = color + kind; if (!paint.has(key)) paint.set(key, kind === "glass" ? new THREE.MeshStandardMaterial({ color, transparent: true, opacity: 0.28, roughness: 0.05 }) : kind === "light" ? new THREE.MeshStandardMaterial({ color, emissive: color, emissiveIntensity: 0.75, roughness: 0.9 }) : new THREE.MeshStandardMaterial({ color, roughness: color === METAL ? 0.35 : 0.78, metalness: color === METAL ? 0.7 : 0 })); return paint.get(key); };
  const mesh = (geometry, material, shadow = true) => { const m = new THREE.Mesh(geometry, material); m.castShadow = shadow; m.receiveShadow = true; return m; };
  // the floor: boards of slightly different tone
  const c = document.createElement("canvas"); c.width = c.height = 512; const pen = c.getContext("2d"); if (room.tiles) { pen.fillStyle = tone(room.floor, -9); pen.fillRect(0, 0, 512, 512); for (let i = 0; i < 4; i++) for (let j = 0; j < 4; j++) { pen.fillStyle = tone(room.floor, ((i * 3 + j * 5) % 4) - 1); pen.fillRect(i * 128 + 2, j * 128 + 2, 124, 124); } } else for (let i = 0; i < 8; i++) for (let j = -1; j < 2; j++) { pen.fillStyle = tone(room.floor, ((i * 7 + j * 5) % 5) * 1.6 - 3); pen.fillRect(i * 64, j * 340 + (i % 3) * 110, 63, 339); pen.fillStyle = tone(room.floor, -14); pen.fillRect(i * 64 + 63, 0, 1, 512); pen.fillRect(i * 64, j * 340 + (i % 3) * 110 + 339, 64, 1); }
  const boards = new THREE.CanvasTexture(c); boards.wrapS = boards.wrapT = THREE.RepeatWrapping; boards.repeat.set(...(room.tiles ? [0.42, 0.42] : [0.9, 0.45])); boards.colorSpace = THREE.SRGBColorSpace; boards.anisotropy = 8; const outline = outlineOf(room), ground = mesh(new THREE.ShapeGeometry(new THREE.Shape(outline.map(([x, y]) => new THREE.Vector2(x / 100, -y / 100)))), new THREE.MeshStandardMaterial({ map: boards, roughness: 0.62 }), false); ground.rotation.x = -Math.PI / 2; scene.add(ground); const lid = new THREE.Mesh(new THREE.ShapeGeometry(new THREE.Shape(outline.map(([x, y]) => new THREE.Vector2(x / 100, y / 100)))), new THREE.MeshStandardMaterial({ color: "#f6f3ec", roughness: 1, emissive: "#f6f3ec", emissiveIntensity: 0.25 })); lid.rotation.x = Math.PI / 2; lid.position.y = H; scene.add(lid);
  const k = room.units === "in" ? 2.54 : 1, T = WALL / 100, sides = wallsOf(room).map(w => {
    const g = new THREE.Group(), L = w.length / 100, inside = (s, n) => within(outline, w.x + w.dx * s + w.nx * n, w.y + w.dy * s + w.ny * n), a = inside(-6, -6) ? 0 : T, b = inside(w.length + 6, -6) ? 0 : T, shape = new THREE.Shape([[-a, 0], [L + b, 0], [L + b, H], [-a, H]].map(p => new THREE.Vector2(...p)));
    g.matrixAutoUpdate = false; g.matrix.makeBasis(new THREE.Vector3(w.dx, 0, w.dy), new THREE.Vector3(0, 1, 0), new THREE.Vector3(-w.dy, 0, w.dx)).setPosition(w.x / 100, 0, w.y / 100); const inward = -w.dy * w.nx + w.dx * w.ny > 0, z0 = inward ? -T : 0;
    for (const o of (room.openings || []).filter(o => wallNamed(wallsOf(room), o.wall).name === w.name)) { const x0 = o.at * k / 100, x1 = x0 + o.width * k / 100, y0 = o.type === "window" ? (o.sill ?? 90) * k / 100 : 0.001, y1 = Math.min(H - 0.05, y0 + (o.height ? o.height * k / 100 : o.type === "window" ? 1.2 : 2.05)), hole = new THREE.Path([[x0, y0], [x1, y0], [x1, y1], [x0, y1]].map(p => new THREE.Vector2(...p))); shape.holes.push(hole);
      const frame = (x, y, w, h) => { const m = mesh(new THREE.BoxGeometry(w, h, T + 0.03), stuff(WHITE)); m.position.set(x, y, z0 + T / 2); g.add(m); }, t = 0.045; frame((x0 + x1) / 2, y1 - t / 2, x1 - x0, t); frame(x0 + t / 2, (y0 + y1) / 2, t, y1 - y0); frame(x1 - t / 2, (y0 + y1) / 2, t, y1 - y0);
      if (o.type === "window") { frame((x0 + x1) / 2, y0 + t / 2, x1 - x0 + 0.1, t); frame((x0 + x1) / 2, (y0 + y1) / 2, 0.035, y1 - y0); const pane = new THREE.Mesh(new THREE.PlaneGeometry(x1 - x0, y1 - y0), new THREE.MeshBasicMaterial({ color: "#dcecf5", side: THREE.DoubleSide, transparent: true, opacity: 0.75 })); pane.position.set((x0 + x1) / 2, (y0 + y1) / 2, z0 + T / 2); g.add(pane); }
      else if (o.type === "closet") for (const [n, off] of [[0, 0.02], [1, 0.05]]) { const wide = (x1 - x0) / 2 + 0.02, panel = mesh(new RoundedBoxGeometry(wide, y1 - t, 0.025, 2, 0.006), stuff("#efe6d6")); panel.position.set(n ? x1 - wide / 2 : x0 + wide / 2, (y1 - t) / 2, z0 + T / 2 + (inward ? off : -off)); const grip = mesh(new THREE.BoxGeometry(0.02, 0.3, 0.012), stuff(METAL)); grip.position.set(n ? x0 + (x1 - x0) / 2 + 0.07 : x0 + (x1 - x0) / 2 - 0.07, 1.05, panel.position.z + (inward ? 0.018 : -0.018)); g.add(panel, grip); }
      else if (o.type === "door") { const leaf = mesh(new RoundedBoxGeometry(x1 - x0 - t * 2, y1 - t, 0.04, 2, 0.008), stuff("#e9e2d4")); leaf.position.set((x0 + x1) / 2, (y1 - t) / 2, z0 + T / 2); const knob = mesh(new THREE.SphereGeometry(0.025, 16, 12), stuff(METAL)); knob.position.set(o.hinge === "end" ? x0 + 0.12 : x1 - 0.12, 1.02, inward ? 0.02 : -0.02); g.add(leaf, knob); } }
    const body = mesh(new THREE.ExtrudeGeometry(shape, { depth: T, bevelEnabled: false }), stuff(room.walls)); body.position.z = z0; const board = mesh(new THREE.BoxGeometry(L, 0.07, 0.015), stuff(WHITE)); board.position.set(L / 2, 0.035, inward ? 0.008 : -0.008); g.add(body); if (!(room.openings || []).some(o => DOORS.includes(o.type) && wallNamed(wallsOf(room), o.wall).name === w.name)) g.add(board); scene.add(g); return { g, w }; });
  const camera = new THREE.PerspectiveCamera(38, 1, 0.05, 60), orbit = new OrbitControls(camera, renderer.domElement); orbit.target.copy(middle); orbit.enableDamping = true; orbit.maxPolarAngle = 1.5; orbit.minDistance = 1.2; orbit.maxDistance = 16; const pieces = new THREE.Group(); scene.add(pieces); let mode = "space", yaw = 0, pitch = -0.08, held = new Set(), loader = null; const files = new Map();
  /** From the corner from which nothing tall stands in the way and the window is to be seen. */
  const corner = () => { let best = 0.72, least = Infinity; for (let i = 0; i < 4; i++) { const a = 0.72 + i * Math.PI / 2, dx = Math.sin(a), dy = Math.cos(a), bad = all.reduce((sum, o) => sum + (o.h > 110 && !LOW(o) && ((o.x / 100 - W / 2) * dx + (o.y / 100 - D / 2) * dy) / Math.hypot(W, D) > 0.12 ? o.h : 0), 0) + (room.openings || []).reduce((sum, o) => { const w = wallNamed(wallsOf(room), o.wall); return sum + (w.nx * dx + w.ny * dy < 0 ? (o.type === "window" ? 90 : 20) : 0); }, 0); if (bad < least - 1) { least = bad; best = a; } } return best; };
  const home = () => { const r = Math.hypot(W, D) * 1.36 * Math.max(1, 1.3 / camera.aspect), a = corner(); camera.position.set(W / 2 + Math.sin(a) * r * 0.8, 0.5 + r * 0.62, D / 2 + Math.cos(a) * r * 0.8); orbit.target.copy(middle); };
  /** A GLB for one piece: a file beside the page, or one put into the page as globalThis.__files[name] (base64). */
  const glb = async name => { if (!files.has(name)) files.set(name, (async () => { loader ??= new (await import("three/addons/loaders/GLTFLoader.js")).GLTFLoader(); const inside = globalThis.__files?.[name]; return (inside ? await loader.parseAsync(Uint8Array.from(atob(inside), ch => ch.charCodeAt(0)).buffer, "") : await loader.loadAsync(name)).scene; })()); return (await files.get(name)).clone(true); };
  const spot = (x, y) => within(outline, x, y) && apart(outline, x, y) > 22 && all.every(o => LOW(o) || o.hull.every(p => !within(p, x, y) && apart(p, x, y) > 16));
  const api = {
    furnish(list) {
      for (const g of [...pieces.children]) { g.traverse(m => m.geometry && !m.userData.kept && m.geometry.dispose()); pieces.remove(g); }
      for (const o of list) { const g = new THREE.Group(); g.position.set(o.x / 100, (o.lift + (o.type === "rug" ? 0.1 : 0)) / 100, o.y / 100); g.rotation.y = -rad(o); pieces.add(g);
        const build = () => { for (const [shape, color, x, y, z, w, h, d, r, kind] of o.base.make(o.w, o.d, o.h, o.color, o)) { const look = typeof r === "string" ? r : kind || "", soft = Math.min(typeof r === "number" ? r : 0.6, w / 2.02, h / 2.02, d / 2.02) / 100, geometry = shape === "b" ? soft > 0.0015 ? new RoundedBoxGeometry(w / 100, h / 100, d / 100, soft > 0.02 ? 4 : 2, soft) : new THREE.BoxGeometry(w / 100, h / 100, d / 100) : shape === "c" ? new THREE.CylinderGeometry(0.5, 0.5, 1, 32).scale(w / 100, h / 100, d / 100) : new THREE.SphereGeometry(0.5, 28, 20).scale(w / 100, h / 100, d / 100), m = mesh(geometry, stuff(color, look), !look); m.position.set(x / 100, (y + h / 2) / 100, z / 100); g.add(m); } };
        if (!o.model) build(); else glb(o.model).then(scene3 => { const box = new THREE.Box3().setFromObject(scene3), s = box.getSize(new THREE.Vector3()), f = Math.min(o.w / 100 / s.x, o.h / 100 / s.y, o.d / 100 / s.z), mid = box.getCenter(new THREE.Vector3()); scene3.traverse(m => { if (m.isMesh) { m.castShadow = m.receiveShadow = true; m.userData.kept = true; } }); scene3.scale.multiplyScalar(f); scene3.position.set(-mid.x * f, -box.min.y * f, -mid.z * f); g.add(scene3); }).catch(build); }
    },
    look(view) { mode = view; orbit.enabled = view === "space"; if (view === "space") { camera.fov = 38; home(); } else { camera.fov = 68; const door = (room.openings || []).find(o => DOORS.includes(o.type)), w = door && wallNamed(wallsOf(room), door.wall), s = door && (door.at + door.width / 2) * k; let x = door ? w.x + w.dx * s + w.nx * 45 : room.width / 2, y = door ? w.y + w.dy * s + w.ny * 45 : room.depth / 2; camera.position.set(x / 100, 1.6, y / 100); yaw = Math.atan2(-(room.width / 2 - x), -(room.depth / 2 - y)); pitch = -0.12; } camera.updateProjectionMatrix(); size3(); },
    step(dir, on) { on ? held.add(dir) : held.delete(dir); }, picture() { frame(0); return renderer.domElement.toDataURL("image/png"); },
  };
  const size3 = () => { const w = host.clientWidth, h = host.clientHeight; if (!w || !h) return; renderer.setPixelRatio(Math.min(2, devicePixelRatio)); renderer.setSize(w, h, false); const was = camera.aspect; camera.aspect = w / h; camera.updateProjectionMatrix(); if (mode === "space" && Math.abs(was - camera.aspect) > 0.2) home(); }; new ResizeObserver(size3).observe(host);
  renderer.domElement.addEventListener("pointerdown", e => { if (mode !== "walk") return; renderer.domElement.setPointerCapture(e.pointerId); let x = e.clientX, y = e.clientY; const move = v => { yaw += (v.clientX - x) * 0.005; pitch = Math.max(-1.2, Math.min(1.2, pitch + (v.clientY - y) * 0.004)); x = v.clientX; y = v.clientY; }, up = () => { renderer.domElement.removeEventListener("pointermove", move); renderer.domElement.removeEventListener("pointerup", up); renderer.domElement.removeEventListener("pointercancel", up); }; renderer.domElement.addEventListener("pointermove", move); renderer.domElement.addEventListener("pointerup", up); renderer.domElement.addEventListener("pointercancel", up); });
  const KEY = { ArrowUp: "on", KeyW: "on", ArrowDown: "back", KeyS: "back", ArrowLeft: "left", KeyA: "left", ArrowRight: "right", KeyD: "right" }; addEventListener("keydown", e => { if (mode === "walk" && state.view === "walk" && KEY[e.code]) { e.preventDefault(); held.add(KEY[e.code]); } }); addEventListener("keyup", e => held.delete(KEY[e.code])); addEventListener("blur", () => held.clear());
  let last = 0; const frame = t => { const dt = Math.min(0.05, (t - last) / 1000 || 0); last = t;
    if (mode === "walk") { if (held.has("left")) yaw += dt * 1.9; if (held.has("right")) yaw -= dt * 1.9; const go = (held.has("on") ? 1 : 0) - (held.has("back") ? 1 : 0); if (go) { const x = camera.position.x * 100 - Math.sin(yaw) * go * dt * 130, y = camera.position.z * 100 - Math.cos(yaw) * go * dt * 130; if (spot(x, camera.position.z * 100)) camera.position.x = x / 100; if (spot(camera.position.x * 100, y)) camera.position.z = y / 100; } camera.rotation.set(pitch, yaw, 0, "YXZ"); } else orbit.update();
    lid.visible = mode === "walk"; for (const { g, w } of sides) g.visible = mode === "walk" || (camera.position.x * 100 - w.x) * w.nx + (camera.position.z * 100 - w.y) * w.ny > -4; renderer.render(scene, camera); };
  size3(); renderer.setAnimationLoop(t => { if (state.view !== "plan") frame(t); }); return api;
}

// ---------- 7. Buttons ----------
pick("#assumed").textContent = room.assumed ? "Assumed: " + room.assumed : ""; pick("#title").textContent = room.title; pick("#area").textContent = size(room.width, room) + " × " + size(room.depth, room);
for (const b of document.querySelectorAll("#views button")) b.addEventListener("click", () => show(b.dataset.view));
for (const b of document.querySelectorAll("#steps button")) for (const [type, on] of [["pointerdown", true], ["pointerup", false], ["pointerleave", false], ["pointercancel", false]]) b.addEventListener(type, e => { e.preventDefault(); stage?.step(b.dataset.step, on); });
pick("#reset").addEventListener("click", () => { state.items[state.layout] = copy(LAYOUTS[state.layout].items); state.chosen = null; update(); });
pick("#give").addEventListener("click", async () => { const text = JSON.stringify({ layout: now().name, items: now().items }), area = pick("#text"); area.value = text; area.hidden = false; area.select(); try { await navigator.clipboard.writeText(text); pick("#hint").textContent = "Copied. Paste it into the chat to go on from here."; } catch (e) { pick("#hint").textContent = "Copy this text and paste it into the chat to go on from here."; } });
pick("#save").addEventListener("click", async () => { let url; if (state.view !== "plan" && stage) url = stage.picture(); else { const svg = pick("#plan svg").cloneNode(true), css = document.querySelector("style").textContent, vb = svg.viewBox.baseVal, s = 2000 / vb.width; svg.setAttribute("width", vb.width * s); svg.setAttribute("height", vb.height * s); svg.prepend(el("rect", { x: vb.x, y: vb.y, width: vb.width, height: vb.height, fill: "#ffffff" })); const style = document.createElementNS(NS, "style"); style.textContent = css; svg.prepend(style); const image = new Image(); image.src = "data:image/svg+xml;charset=utf-8," + encodeURIComponent(new XMLSerializer().serializeToString(svg)); await image.decode(); const cv = document.createElement("canvas"); cv.width = vb.width * s; cv.height = vb.height * s; cv.getContext("2d").drawImage(image, 0, 0); url = cv.toDataURL("image/png"); } if (self === top) return el("a", { href: url, download: "room-plan" }).click(); let shot = pick("#shot"); if (!shot) { shot = new Image(); shot.id = "shot"; shot.style.cssText = "display: block; width: 100%; margin-top: 10px; border-radius: 14px"; pick("#hint").after(shot); } shot.alt = "Picture of the " + (state.view === "plan" ? "plan" : "room"); shot.src = url; pick("#hint").textContent = "To save the picture below, click it with the right button, or press and hold it on a phone."; shot.scrollIntoView({ block: "nearest" }); });
update(); show("plan");
</script>
</html>
```
