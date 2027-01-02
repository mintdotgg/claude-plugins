---
name: react-three-fiber
description: Builds 3D for React apps with React Three Fiber and drei - product viewers and configurators, 3D hero sections, scroll stories, interactive scenes, small browser games with Rapier physics - in Vite or Next.js. Loads GLB models, sets light and shadows, keeps it fast on phones, and repairs blank canvases, slow scenes, hydration errors and flickering. Use when someone works with react-three-fiber, R3F, drei, react-three/rapier or postprocessing, wants a three.js scene or a 3D model inside a React or Next.js site, or has a Canvas that stays empty or stutters.
---

# React Three Fiber

A scene that loads quickly, looks like a photo studio rather than a test room, and doesn't drain the phone.

- `references/scenes.md`: six scenes with their parts and numbers: product viewer, configurator, hero, scroll story, room, small game. Read the one that fits.
- `references/rules.md`: versions, Next.js, loading, light, speed. Read it before you write the first component.
- `references/fixes.md`: what they see, why, what to change. Read it before you answer a question about a fault.
- `references/models.md`: free 3D models that suit a website, with their heights.

## Begin at once

- **Look at `package.json` first:** React 19 needs `@react-three/fiber` 9 and drei 10, React 18 needs fiber 8 and drei 9. A wrong pair is the most common reason why nothing starts.
- **They say what it is for:** choose the scene from `scenes.md` and build it whole, with a model in it. Not an orange cube.
- **They have a fault:** the cause in a sentence, the change, how they can see that it works.
- **Do they need 3D at all?** A picture that doesn't turn is better as a picture. Say so once, if that is the case.

Write in the style of their project: TypeScript or not, their folders, their way with CSS. Answer in their language.

**`search_free_3d_models` is not there?** Look for it by name first, tools can load late. If you don't find it, the plugin's connector isn't connected yet. In the Claude apps the user has to connect it once. Say so in one line: "To search the free models and see them here, open **Plugins** in Claude, choose React Three Fiber and press **Connect** under **Connectors**. It needs no account." In a company's organization an owner adds it. Mention it only once, and go on with simple shapes until then.

## The order that works

1. **A Canvas with a height,** a model, `Environment`, `ContactShadows`. That already looks like something. Show it.
2. **The camera:** where does one look from, and what fills the picture on a phone held upright? `Bounds` or a distance from the size of the model.
3. **One movement with a meaning:** it turns with the finger, it opens, it changes color. Not everything floats and spins.
4. **Loading:** a picture or a quiet placeholder in the same place, so that the page doesn't jump.
5. **Speed on a phone,** before the next idea.
6. **Without 3D:** what does somebody see whose device has no WebGL, or who wants less motion?

## When you write components

- The scene in its own file, apart from the page. In Next.js it is a client component and is loaded without server rendering; `rules.md` says how.
- Things that move change in `useFrame`, through a ref, times `delta`. Never `setState` in `useFrame`: that renders React 60 times a second.
- Models with `useGLTF` and `preload`, in `Suspense`. The same model several times: `Clone`. When there are many: `Instances` for a model of one mesh, `Merged` for one with several parts.
- Geometry and material in JSX or in `useMemo`, not with `new` in the body of a component.
- Props for what the page decides (color, model, open), callbacks for what it wants to know (clicked, loaded).
- Whole files that run, with their imports. Then what one should see.

## Models

Choose from `models.md` or search with one or two plain words, and show one that matters with `show_free_3d_model`. Save the file into the project's `public/models`, so that the site doesn't depend on somebody else's. A file up to 1 MB is fine for a first screen, up to 3 MB further down. All are CC0: free for commercial sites, no credit needed.

Their own product? Ask for a GLB. If there is only a photo, say that it needs a model first, and build the viewer with one from the list until it is there.

## Be honest

- If you can run the project and take a picture of it, do that before you say it's done. If not, say that you haven't seen it.
- Frames per second on your machine say nothing about a phone of three years ago.
- Text belongs in HTML on top of the canvas, not in the scene: for reading, for search engines and for screen readers.

## Next time

Don't count on having this chat next time. When something is finished, or when they stop, a line to paste next time:

`R3F 9, Next 16 · chair configurator · works: model, three fabrics, phone · not yet: legs, price · next: price, link that keeps the choice · fault open: shadow flickers while turning`
