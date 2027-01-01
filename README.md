# BINARY: CYBER-DUNGEON

A procedurally generated, mobile-first educational game for Malaysian Form 1 *Asas Sains Komputer* (ASK), **Chapter 2.1: Binary Number System** (standards 2.1.1 to 2.1.6, DSKP TP1 to TP5).

You are trapped in a corrupted industrial network facility. Explore the maze, avoid the security robots, decrypt the Data Caches by answering binary questions, then extract through the portal and upgrade for the next, harder dungeon. There is no combat: you sprint, sneak and dash.

Built with React, TypeScript, Vite, Three.js (React Three Fiber + Drei), Tailwind CSS, Zustand, Zod, Framer Motion and Vitest. It runs fully offline and needs no backend.

## Quick start

```bash
npm install
npm run dev        # development server (http://localhost:5173)
npm test           # unit tests (Vitest)
npm run build      # type-check + production build into dist/
npm run preview    # serve the production build locally
```

Requires Node.js 20 or newer.

## Controls

| Action | Mobile | Desktop |
| --- | --- | --- |
| Move | Virtual joystick | W A S D |
| Rotate camera | Drag on the screen | Drag with the mouse, or Left / Right arrows |
| Sprint | Sprint button | Left Shift |
| Sneak (detection radius -45%) | Sneak button | C |
| Dash | Dash button | Q |
| Interact (cache, portal) | Prompt button | E |
| Study Notes | Notes button | Notes button |
| Mute | Audio button | Audio button, or M |

## Game loop

1. **Explore and evade.** A Recursive Backtracker maze (odd grid, about 18% extra wall openings for escape loops) is generated for every level. Standard and Scout robots patrol with vision cones, line-of-sight checks and proximity detection.
2. **Decrypt and learn.** Each dungeon has 4 to 5 Data Caches. Opening one pauses the game (Safe State) and shows a multiple-choice question. Correct: credits, score, loot. Wrong: -20 health, the correct answer with a step-by-step explanation, and an 8 second alarm.
3. **Upgrade and progress.** When every cache is decrypted the portal unlocks. It opens the Upgrade Shop (Movement Speed, Stamina and Dash, Radar and Vision), then the next dungeon.

Question difficulty follows the level: Level 1 uses TP1 to TP2, Level 2 uses TP2 to TP3, Level 3 and above use TP3 to TP5 (ASCII questions come with a lookup drawer). Options are shuffled with Fisher-Yates, and questions are not repeated within a run while unused ones remain.

## Graphics quality

Settings offers four presets. **Ultra 4K** renders at the full device pixel ratio with 4096 px procedural textures, 4096 px shadows, 8x MSAA, HDR bloom, volumetric lamp shafts, ground mist, film grain, chromatic aberration and a color grade. It needs a strong GPU, so the game starts on High (desktop) or Medium / High (phones) and Ultra is opt-in.

All geometry, textures (albedo, normal, roughness) and audio are generated in code. There are no downloaded models, images or sound files.

## Project structure

```
src/
  app/          App shell and error boundary
  components/   HUD, radar, touch controls, modals, menu and game over screens
  scenes/       React Three Fiber scene: dungeon, robots, player, effects, camera
  systems/      Pure game logic: player, enemy AI, collision, game loop, runtime state
  generation/   Maze (Recursive Backtracker) and dungeon layout
  data/         Question bank, study notes, ASCII table, upgrades, audio config, constants
  stores/       Zustand stores (game state, single-modal manager, settings)
  services/     Audio manager, local records, leaderboard adapters, storage
  hooks/        Keyboard input, Three.js resource disposal
  utils/        Seeded RNG, binary maths, procedural textures
  types/        Shared TypeScript types
tests/          Vitest suites: generation, question bank, simulation, progression
public/         PWA manifest, service worker, icons
```

Rendering, gameplay, generation, AI, educational content, UI, persistence and audio are kept in separate modules. Game rules (answer checking, rewards, damage, purchases) live in `src/stores/gameStore.ts` and `src/systems/`, never in UI components.

## Audio

`src/data/audioConfig.ts` is the single audio configuration. Every sound is a small synth recipe played through the Web Audio API on separate BGM and SFX channels. To use a recorded file instead, put it in `public/assets/audio/` and set that entry's `src` (for example `assets/audio/dash.mp3`). A missing or broken file falls back to the recipe, so audio can never break the game.

## Records and leaderboard

- **Local records** (best score, highest level, total loot, top 20 runs) are stored in LocalStorage and validated with Zod. The leaderboard labels them "This device".
- **Global leaderboard (optional).** LocalStorage is not a global leaderboard. A real one needs a backend. The game ships a Supabase adapter (`src/services/leaderboard.ts`) that turns on only when credentials exist.

Setup:

1. Create a Supabase project and run this SQL:

   ```sql
   create table public.leaderboard (
     id bigint generated always as identity primary key,
     name text not null check (char_length(name) between 1 and 16),
     score integer not null check (score >= 0),
     level integer not null check (level >= 1),
     loot integer not null check (loot >= 0),
     created_at timestamptz not null default now()
   );
   alter table public.leaderboard enable row level security;
   create policy "read scores" on public.leaderboard for select using (true);
   create policy "submit scores" on public.leaderboard for insert with check (true);
   ```

2. Copy `.env.example` to `.env.local` and fill in `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
3. Restart `npm run dev`. The Leaderboard now has a Global tab.

Never commit `.env.local`. Only the public anon key belongs in the client. Scores are sent from the browser, so treat the global board as a friendly class ranking, not a tamper-proof one.

## Tests

`npm test` covers:

- **Generation:** odd grid, full connectivity, reachable spawn, caches and exit, different layouts per seed.
- **Education:** all six standards present, every calculation re-computed by code, ASCII table against real codes, option shuffling keeps the correct index, tier ranges, used-question tracking, five note tabs.
- **Simulation:** sprint, sneak, dash, stamina, wall and obstacle collision, patrol, vision cone, line of sight, sneak radius, alarm.
- **Progression:** quiz flow, rewards and penalties, single-modal rule, exit unlock, upgrade purchase, next level, game over and records.

## Publish to GitHub and deploy to GitHub Pages

```bash
git init
git add .
git commit -m "Binary: Cyber-Dungeon"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Then, in the repository on GitHub, open **Settings > Pages** and set **Source** to **GitHub Actions**. The workflow in `.github/workflows/deploy.yml` runs the tests, builds and deploys on every push to `main`. The Vite `base` is relative (`./`), so the site works under any repository name.

For the optional global leaderboard on the deployed site, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` under **Settings > Secrets and variables > Actions**.

`npm run build:single` also produces `dist-single/index.html`, the whole game in one file.

## Install as an app (PWA)

Open the deployed site on a phone and choose **Add to Home Screen**. The game then starts full screen and works offline.

## Curriculum scope

Only ASK Form 1 Chapter 2.1: 2.1.1 binary and decimal numbers, 2.1.2 binary to decimal, 2.1.3 decimal to binary (Repeated Division by 2 and Place-Value Subtraction), 2.1.4 binary addition, 2.1.5 binary subtraction, 2.1.6 ASCII. Chapter 2.2 and other topics are not included.
