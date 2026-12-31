<h1 align="center">
  <img src="assets/brand/readme/banner.svg" alt="Sandalroad. Walk through the places of the Bible." width="750">
</h1>

<p align="center">
  <img src="assets/brand/readme/badge-worlds.svg" alt="3D worlds">
  <img src="assets/brand/readme/badge-browser.svg" alt="In your browser">
  <img src="assets/brand/readme/badge-dev.svg" alt="In development">
</p>

Sandalroad is a catalog of realistic 3D worlds set in Bible times. You pick a place, it loads in your browser, and you walk through it: down the street, through the market, up the stairs to the roof.

> [!NOTE]
> Sandalroad is just starting. There is no world to walk through yet, and this page describes the plan.

## What it will be

- **A catalog of places.** Villages, cities, and the roads between them, each one a world of its own.
- **Worlds at human scale.** You see each place from eye level, and you can go inside the houses.
- **Movement that feels right.** Stairs, slopes, and walls behave the way you expect, with a mouse, a touchpad, a keyboard, or your fingers.
- **Sound that belongs to the place.** Wind, birds, and voices come from where they are, and your footsteps change with the ground.
- **Careful history.** Buildings, clothes, and tools follow what archaeologists have found. Each world lists its sources and says what is made up.

## The first world

The first world is one street in first-century Jerusalem, with a house you can enter and a courtyard. It stays small until the light, the movement, and the sound are right. Every later world builds on the same engine.

## The planned stack

| Part | Choice |
| --- | --- |
| Language and build | [TypeScript](https://www.typescriptlang.org) and [Vite](https://vite.dev) |
| Rendering | [Three.js](https://threejs.org) with its WebGPU renderer, and WebGL 2 for older browsers |
| Catalog and menus | [React](https://react.dev) |
| Movement | [Rapier](https://rapier.rs) |
| Paths for people and animals | [recast-navigation](https://github.com/isaac-mason/recast-navigation-js) |
| 3D models | [Blender](https://www.blender.org), exported as glTF |
| Sound | The [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) |

## Why the name

People in Bible times mostly got around on foot, in sandals, on dusty roads. That is how you see these places too.

The logo, icons, and colors are in [assets/brand](assets/brand/README.md).

## License

[MIT](LICENSE)
