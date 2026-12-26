# Chai Storm

**There is a storm in my chai. And someone is sailing it.**

A clay kulhad of hot chai stands on a wooden table. A paper boat with a tiny lantern floats in it. The steam rises, turns into a cloud, and a real storm breaks out inside the cup: lightning, rain and high waves. Then a small sun rises out of the chai.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- Volumetric clouds: light travels through them step by step, and lightning makes them glow from inside
- Chai waves with sharp crests, foam and reflections
- An origami boat made of ten flat triangles, lifted and tilted by the real waves under it
- Rain, lightning, thunderclouds, sunrise and a rainbow standing in the cup
- Camera focus like a macro photo
- Make your own storm: click to throw lightning
- No image files, no video footage, no 3D models, no libraries

## Technologies

JavaScript and WebGL2. Every pixel is calculated in GLSL shaders (ray marching).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox and a computer with a reasonably fast graphics card.

To change the code: Node.js 18 or newer. `npm install` downloads esbuild, which joins the source files into one.

## Installation

Unzip `Chai_Storm.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `storm.js`, so it also works offline. The first picture can take a few seconds.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Buttons, or `1` to `4` | Jump to Steam, Cloud, Storm or Dawn |
| Click, or `L` | Lightning. After the story ends, it also brings the storm back for a few seconds |
| Drag | Orbit the camera |
| Scroll | Zoom |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

**Slow computer?** The page lowers its resolution by itself. You can also make the window smaller, or add `?scale=0.5` to the address.

## Project structure

```
Chai_Storm/
├── index.html
├── style.css
├── storm.js            the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         puts every frame together, controls
    ├── story.js        weather, lightning, boat path, camera
    ├── sea.js          the wave formula
    ├── cup.js          table, clay cup, chai and paper boat
    ├── cloud.js        steam and storm clouds
    ├── light.js        room and lights
    ├── film.js         rain, lightning, rainbow, focus, colour
    └── gl.js           small WebGL2 helpers and cloud noise
```

## How it works

1. `sea.js` adds waves of different sizes and directions. The same formula runs twice: on the graphics card for the picture, and in JavaScript for the boat.
2. The boat reads the wave height in front, behind, left and right of it. That gives its height and its tilt.
3. `cloud.js` walks along every line of sight through the cloud and asks at each step how much light arrives there.
4. `film.js` adds rain, lightning and camera focus.

## Make it yours

- Wave height: `rough` in `src/story.js`
- Lightning times: `strikes` in `src/story.js`
- Colour of the chai: `vec3 chai` in `src/cup.js`
- Camera: `SHOTS` in `src/story.js`
