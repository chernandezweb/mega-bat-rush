# Mega Bat Rush

A 3D infinite-progression arcade baseball game built with **TypeScript**, **Three.js**, **Vite**, and a serverless global leaderboard backed by **Netlify Functions & Blobs**.

**Live Demo:** https://chernandezweb.github.io/mega-bat-rush/

## Features

- **3D WebGL Stadium & Physics:** Real-time Three.js scene with dynamic camera tracking, lighting, pitch trajectories, and swing-timing hit detection.
- **Infinite Progression Loop:** Earn coins from each swing to upgrade Bat power, Muscle strength, and Income multipliers, unlock new parks, and challenge boss duels.
- **Serverless Global Leaderboard:** Persistent cross-player high scores stored via Netlify Functions and `@netlify/blobs`.
- **Multi-Language & Mobile-First Controls:** Responsive touch and desktop controls with built-in i18n support and synthesized Web Audio sound effects.

## Tech Stack

- **Language:** TypeScript
- **3D Rendering:** Three.js (WebGL)
- **Build Tool:** Vite
- **Backend / Storage:** Netlify Functions & Netlify Blobs

## Project Structure

```text
mega-bat-rush/
├── netlify/functions/   # Serverless leaderboard API endpoints
├── public/              # Icons, textures, and static assets
└── src/
    ├── main.ts          # Entry point and UI bootstrapping
    ├── game.ts          # Core game loop, swing timing, and scoring
    ├── world.ts         # Three.js scene, stadium, lighting, and camera
    ├── state.ts         # Progression, upgrades, and local persistence
    ├── leaderboard.ts   # Global leaderboard client
    ├── audio.ts         # Procedural sound effects
    └── i18n.ts          # Localization strings
```

## Local Development

```bash
npm install
npm run dev
```

Build for production:

```bash
npm run build
```
