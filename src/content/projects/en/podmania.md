---
title: 'PodMania'
description: 'An AI-assisted 3D racing game with custom physics, procedural tracks, AI opponents and cloud leaderboards. Built for the browser.'
pubDate: '2026-12-10'
heroImage: '../../../assets/projects/podmania/hero.jpg'
technologies: ['TypeScript', 'Three.js', 'Vite', 'Python', 'Blender', 'Firebase', 'Web Audio', 'PWA', 'Playwright']
link: 'https://szymonpucher.github.io/podmania/'
---

PodMania is a browser-based 3D racing game and an experiment in building a substantial application without a dedicated game engine. Two independently controlled turbines make steering, heat management, jumps and landing technique part of the driving model.

The project grew from 25 tracks into **60 time-trial courses and 10 dedicated AI-racing circuits**. It now includes global time-trial leaderboards, four vehicle configurations, the Canyon Crown story campaign with 12 distinct rivals, and Free Race with races, duels, knockouts and no-wreck events. Players can use a keyboard, gamepad or touch controls and switch between chase and first-person cameras.

**[Play PodMania](https://szymonpucher.github.io/podmania/)** · [Source code on GitHub](https://github.com/SzymonPucher/podmania)

## Engineering challenges

- **Simulation and rendering.** The TypeScript physics model advances at a fixed 120 Hz, separately from Three.js rendering. It handles differential thrust, hover suspension, collisions, heat, damage and landing boosts. The simulation also drives computer-controlled rivals, so the racing logic can be exercised without relying on manual gameplay.
- **Data-driven track generation.** Tracks are defined as control points and reusable terrain elements rather than hand-modelled meshes. The builder derives spline-based geometry, collision data, surface properties, checkpoints and alternative routes from these definitions. This allows expanding the track library without duplicating core logic.
- **Racing AI.** The AI architecture separates route and speed profiles, low-level driving and race management. Rivals select routes and use vehicle-specific abilities; tactical decisions include overtaking, defending and managing heat. The same vehicle simulation underpins both human and AI driving.
- **3D asset pipeline and performance.** Blender-generated player and rival models use baked textures and procedural fallbacks. For rivals, selective loading and three levels of detail keep rendering costs under control. A first-person cockpit includes gauges and throttle controls driven by live telemetry. Web Audio mixes engine and collision sounds according to the simulation, with a soundtrack alongside them.

![Examples of terrain and biome design](../../../assets/projects/podmania/biomes.jpg)

## Reliability and delivery

The project uses automated headless simulations and browser-based verification to assess tracks, racing lines and physics changes. For example, when a roughly 9,300-line track builder was split into focused modules, hashes of geometry, collision data and simulated runs were compared across the original 60 time-trial maps and development maps to verify that the refactor preserved behaviour.

Vite builds the TypeScript application and GitHub Actions deploys it to GitHub Pages. Firebase Authentication and Firestore support optional Google sign-in, cloud saves and leaderboards; local storage and PWA caching keep the single-player game usable offline. The interface supports English and Polish.

## My role

I defined the gameplay and technical direction, wrote specifications and acceptance criteria, playtested the changes and reviewed the implementation. I used AI coding agents, primarily Gemini and Claude, to implement much of the code and to support testing, iteration and asset generation. Keeping the specifications and verification results in the repository helped me manage scope and evaluate changes as the application grew.

The most interesting part for me was turning a growing set of features into a system that could be extended and tested repeatedly, rather than treating each new track or game mode as a separate implementation.

![Examples of AI-generated track artwork](../../../assets/projects/podmania/map-art.jpg)
