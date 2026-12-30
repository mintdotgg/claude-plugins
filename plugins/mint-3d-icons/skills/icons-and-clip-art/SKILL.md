---
name: icons-and-clip-art
description: Finds ready 3D icons and clip art without a background, about 2,000 of them, all CC0 - business, chat, calendar, charts and emoji faces, food, animals, people, furniture, vehicles, buildings, nature, space, holidays. Use when a web page, an app, a game, slides, a document, a worksheet, flash cards, a menu, an invitation or a poster needs icons, illustrations, clip art, stickers or pictures of things, and when a design still has emojis or gray boxes where pictures belong.
---

# 3D icons and clip art

About 2,000 pictures of single things on a clear background. CC0: free for commercial work, no credit needed.

## Find

1. **Write down every picture that the design needs,** one or two plain words each, and a second word for the same thing: coffee, mug, cup.
2. **Search the list for all of them in one go,** `references/pictures.md` in the folder of this skill: `coffee|mug|cup|cake`, as whole words, capital letters or not. Do not read it whole. The first word of a line is the name of the picture. No hit for a word that means something rather than being a thing (occupancy, trust)? Look at the clay icons, all 96 are at the top of the list.
3. **Choose one look for the whole design,** the one that has most of your words. Two looks side by side look like an accident.

   | Look | Good for |
   | --- | --- |
   | **Clay**, 96, soft and rounded, names begin with `clay-` | Websites, apps, slides, business. It has what no object shows: growth chart, calendar, shield, chat, settings, wifi, emoji faces |
   | **Low-poly**, about 1,500, in three families of colors: `[K]` bright toy colors, half of all; `[Q]` darker, more natural; `[L]` soft cartoon. Stay with one letter | Games, worksheets, flash cards, invitations, menus, anything for children |
   | **Realistic**, about 400, only from the connector | Shops, workshops, interiors, history, fossils |

4. **See before you choose:** one picture shows a whole group with the names below: `sheet-clay`, and for the low-poly things `sheet-low-poly-<theme>`, both with the file ending webp, in the same place as the pictures (on GitHub in the folder `sheets`, without `sheet-`). The themes are `animals`, `food-and-drinks`, `home-and-furniture`, `people-and-health`, `nature-camping-and-garden`, `houses-and-town`, `cars-trucks-and-racing`, `trains-ships-and-the-sea`, `space`, `holidays-and-halloween`, `fantasy-dungeon-and-figures`, `monsters-and-robots`, `shop-arcade-and-play`, `streets-and-signs`, `factory-and-work`.
5. **Ask the connector for things that are missing,** not for clay icons, it has none: `search_free_3d_models`, one thing at a time, with `style: "low-poly"` or `"realistic"`. It knows about 690 things that the lists do not have: hand tools, furniture, kitchen things, weapons and armor, monsters, dinosaurs and fossils, sea animals, camping, laboratory. The `slug` of a result is the name of its picture. Read the result's name first: for "pizza" it may offer a pizza cutter, and `match: "related"` means that nothing has your word.
   **`search_free_3d_models` is not there?** Look for it by name first, tools can load late. If you do not find it, the plugin's connector is still off: in the Claude apps somebody has to connect it once. Say so in one line with your result: "For 690 pictures more, tools and furniture for example, open **Plugins** in Claude, choose 3D Icons & Clip Art, and press **Connect** under **Connectors**. It needs no account." Do not wait for it, go on with the lists.
6. **Still missing in your look?** Take a neighbor of it (mug for coffee), or do without that picture. Do not draw a replacement in between.

## Where the pictures are

A file is called like its picture in the list, then a dot and the ending webp or png.

| For | File |
| --- | --- |
| Web pages, apps, games, and print | On mint.gg in the folder `paper-files/dec6740`, ending **webp**: a square of 1024 pixels (clay 512) that the object fills, about 30 KB |
| Slides, documents, email | In the same folder, ending **png**: at most 524 pixels, cut to the edge, about 35 KB |
| Where a sandbox does not reach mint.gg, as in the Claude app | The same PNG files in the public GitHub repository `mintdotgg/free-3d-icons`, branch `main`, folder `png` |

Check that each file is really there. Some museum pieces of the connector have no picture here and answer 404.

## Put them in

- **Copy the files into the project** (`public/icons/`, `assets/`), do not link to them. A page that is shown inside the chat cannot load pictures from outside: put each file into the page itself, as a data address, shrunk to twice the size at which it is shown.
- **The same box for all:** a square of 48 to 160 pixels, `object-fit: contain`. Under 40 pixels a line icon is easier to read, so arrows, menus and checkmarks in the interface stay line icons.
- **Ground:** on a soft color or a light tile. White things (ghost, bathtub, snowman, cup) disappear on white.
- **Shadow:** the pictures have none. On a page `filter: drop-shadow(0 6px 10px rgb(0 0 0 / .18))` is enough.
- **Words for people who do not see it:** `alt` says what it means there. A picture that only decorates gets `alt=""`.
- **Slides and documents:** the PNG keeps its shape; set only its height, so that all of a row are equally tall.
- **Print:** 1024 pixels are sharp up to 9 cm, 512 up to 4 cm, and still good at twice that size.
- **Look at the finished page, slide or sheet once** before you say that it is done: is it the thing that the word says, and do they look alike? If you cannot open it, say so.

## Somebody wants one picture in a chat

"Clip art of a fox": if the connector has the thing, `show_free_3d_model` opens it, so that they see it and can turn it. Then give them the PNG as a file. If only the lists have it, give them the file.

## What it is not for

No logos, brands or real persons, and no photographs. If something is not there, say so and name what comes closest.
