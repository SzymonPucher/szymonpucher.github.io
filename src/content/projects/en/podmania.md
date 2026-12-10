---
title: 'PodMania'
description: 'A browser-based 3D sci-fi podracing time-trial game with twin-engine steering, 60 tracks and global leaderboards.'
pubDate: '2026-12-10'
heroImage: '../../../assets/projects/podmania/hero.jpg'
technologies: ['TypeScript', 'Three.js', 'Vite', 'Firebase', 'Web Audio', 'PWA', 'Playwright']
link: 'https://szymonpucher.github.io/podmania/'
---

PodMania is a 3D time-trial racing game that runs in the browser. It mixes the pure "beat your own time" loop of TrackMania with the feel of a twin-turbine podracer: a small cockpit towed by two huge engines through dirt canyons, ice caves, acid lakes and bridges hanging in space. No install, no account needed. Open the page and race.

The source code is on [GitHub](https://github.com/SzymonPucher/podmania).

## How it plays

### You steer with two engines

There is no steering key. Each engine has its own set of four keys for four power levels: reverse (−30%), 30%, 70% and 100%. You turn by running the engines at different power. Left at 100% and right at 70% gives a gentle right-hand curve. Left at 100% and right in reverse spins the pod on the spot. It feels odd for the first minute and then natural. Gamepads and on-screen touch controls are supported too, and every key can be remapped.

Full power has a cost. Engines at 100% heat up, and an overheated engine damages the hull. Scraping walls and landing badly also hurt the hull, and a damaged pod gets slower in steps until it breaks apart. So a fast run is about managing throttle as much as finding the line.

### Jumps and landing boosts

Many tracks leave the ground: chasm jumps, tabletops, ski jumps, cave mouths, drops onto a lower part of the track. In the air the engines can overload. If you cut thrust before touching down and land cleanly, you get a **Vector Landing Boost**. Chaining clean landings is one of the main skills the game rewards.

### Four pods

Before each run you choose a loadout. Each one changes how a track is best driven:

- **Unmodified Pod**: full base speed and the full landing boost.
- **Nitro Boosters**: a 5-second tank of extra thrust, paid for with heat and hull damage.
- **Cooled Engines**: a coolant tank that lets you stay at full power longer.
- **Flying Engines**: engines that never get damaged in the air, but no landing boost.

![Race setup screen: choose a pod, a difficulty and a track](../../../assets/projects/podmania/race-setup.jpg)

### 60 tracks, medals and leaderboards

The game has **60 tracks** in four difficulty tiers (Easy, Medium, Hard, Expert), 15 per tier, spread across seven biomes: desert, crystal-geode desert, badlands, glacier, skyway, volcanic and "starlight", which is deep space with planets and auroras. There are point-to-point runs, 3-lap circuits and a few marathons longer than three minutes.

Every track has bronze, silver and gold target times. Each medal is a star, so there are 180 stars to collect. Times are saved locally. If you sign in with Google, they are also synced to the cloud and posted to a global leaderboard for each track.

![Four of the seven biomes: desert, glacier, geode desert and badlands](../../../assets/projects/podmania/biomes.jpg)

### Track elements and split routes

The tracks are built from a library of more than 70 terrain elements. Some are classic, like banked berms, halfpipes, whoops, helixes and overpasses. Others are newer and more unusual: ice bridges with low grip and open edges, crosswind zones, ion conduits that accelerate the pod up to around 500 km/h, bottomless gaps, corkscrews banked inward, and wide open arenas where boulder fields force you to slalom.

The newest feature is **split routes**. At a fork the track splits into two branches and you pick one. Some forks are risk against reward: a short, dangerous line against a longer safe one. Others are built so that one route suits a particular pod. A glide valley favours Flying Engines, and a superheated vent tunnel favours Cooled Engines. The right choice depends on your loadout, so the same track plays differently with each pod.

![A failed landing: the pod breaks apart and you respawn at the last checkpoint](../../../assets/projects/podmania/crash.jpg)

## Under the hood

PodMania is written in **TypeScript** (about 38,000 lines) on top of **Three.js**, bundled with **Vite**, and deployed to **GitHub Pages**. It has no game engine, so the physics, track generation, camera, HUD and menus are all custom code.

- **Procedural tracks.** A map is not a 3D model. It is a list of "stations" (control points) with features attached, such as "ice bridge here" or "fork from station 12 to 18". At load time a track builder turns this into a Catmull-Rom spline and generates the road surface, canyon walls, caves, bridges, collision data, surface physics zones and checkpoints. That makes a new track a few hundred lines of data instead of a modelling job.
- **Fixed-timestep physics.** Pod physics runs at a fixed 120 Hz, separate from the frame rate. Rendering interpolates between physics steps, so motion stays smooth at any refresh rate and the outcome of a run does not depend on how fast your computer is. It covers hover height, per-engine thrust and heat, per-surface grip and drag, wall sliding, airborne flight, landings and progressive damage.
- **Audio.** Engine and impact sounds are sampled audio, cut into seamless stereo loops by small Python scripts and mixed live with the Web Audio API according to each engine's power.
- **Firebase.** Google Sign-In and Firestore handle cloud saves and leaderboards. Without them the game falls back to local storage, so it also works fully offline.
- **PWA.** The game can be installed as an app and caches its assets for offline play. It also detects in-app browsers (such as the Messenger browser) and suggests opening the game in a real one.

## Built with AI

PodMania is also my experiment in building a sizeable project with AI as a working partner. I made the design decisions, playtested every change and reviewed the results. Most of the code was written by AI coding agents (Gemini and Claude), working through detailed specs and reviews that live in the repository.

A few things made this work at this size:

- **Specs before code.** Larger changes, such as the expansion from 25 to 60 tracks, started as a written plan with hard rules. For example: never change the original 25 maps, never put a checkpoint inside a fork, and use every new terrain element at least once.
- **Headless verification.** An automated Playwright harness builds every map in a headless browser and checks that the geometry has no broken vertices. It then drives each track with an autopilot using the real physics, to confirm that gaps can be cleared, forks are balanced between pods and gold times are achievable. Before and after a refactor, a hash of every track's geometry and of a simulated run confirms that nothing in gameplay changed.
- **AI-generated art and music.** Every track has its own painted banner, generated with Gemini from a prompt describing that track's layout and biome. The soundtrack is AI-generated as well.

![AI-generated track banners for eight of the 60 tracks](../../../assets/projects/podmania/map-art.jpg)

## Play it

PodMania runs in any modern desktop or mobile browser. A keyboard gives the most control, but a gamepad works well too.

**[Play PodMania →](https://szymonpucher.github.io/podmania/)**
