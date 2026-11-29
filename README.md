# Orbital Watch — Conjunction Logic

A deterministic **3D orbital mechanics and geospatial collision-avoidance puzzle game** built in a zero-build single-file WebGL application (`index.html`) using **Three.js** via CDN.

- **Live GitHub Pages Demo:** [https://candagdeviren.github.io/Conjunction-Logic/](https://candagdeviren.github.io/Conjunction-Logic/)
- **GitHub Repository:** [https://github.com/candagdeviren/Conjunction-Logic](https://github.com/candagdeviren/Conjunction-Logic)
- **Course Peer-Review Portal:** [https://gmt458.hacettepe.edu.tr/](https://gmt458.hacettepe.edu.tr/)

---

## Table of Contents

1. [Game Description & Requirements](#1-game-description--requirements)
2. [Frontend Layout & Wireframe Sketches](#2-frontend-layout--wireframe-sketches)
3. [Progression, Tasks, Lives, Scoring & Temporal Mechanics](#3-progression-tasks-lives-scoring--temporal-mechanics)
4. [JavaScript Libraries & Architecture](#4-javascript-libraries--architecture)
5. [Open Geospatial Datasets & Coordinate Conventions](#5-open-geospatial-datasets--coordinate-conventions)
6. [Implementation Deep Dive (Event Handlers, Closures & DOM)](#6-implementation-deep-dive-event-handlers-closures--dom)
7. [Repository Structure & GitHub Pages Deployment](#7-repository-structure--github-pages-deployment)
8. [AI Learning Reflection & Interaction Log](#8-ai-learning-reflection--interaction-log)
9. [Git Workflow](#9-git-workflow)

---

## 1. Game Description & Requirements

**Orbital Watch (Conjunction Logic)** challenges the player to act as a mission flight-dynamics analyst preventing orbital collisions across a 3D Earth divided into a **20° × 20° latitude–longitude grid** (`18 columns × 8 rows`, spanning `80°S–80°N` and `180°W–180°E`).

Instead of guessing or steering satellites manually in real time, the player solves each conjunction through **arithmetic deduction**:

$$v_{\text{mod}} = v_0 \cdot (1 + \Delta v\%), \qquad t_{\text{zone}} = \frac{L}{v_{\text{mod}}}, \qquad \Delta t = \frac{L}{v_{\text{mod}}} - \frac{L}{v_0}$$

Each satellite travels along its inclined circular orbit at nominal speed $v_0$ (`10.0 u/s` $\Rightarrow T = 36.0\text{ s}$, or `12.0–12.5 u/s` for faster resonators/pursuers). When a satellite crosses a placed **Perturbation Zone** cell, its speed changes strictly over that zone's exact orbital arc length $L$ and reverts cleanly to $v_0$ upon exit. To clear a level, **all satellites must survive 10 full orbital periods (`360.0 s`) without any pair entering the `230 km` collision sphere**.

### Perturbation Zone Instruments

| Map Code | Zone Name | Arc Length $L$ | Speed Modifier $\Delta v\%$ | Transit $\Delta t$ at $v_0 = 10.0\text{ u/s}$ | Polarity Toggle |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **`A.D`** | Atmospheric Drag | `60 u` | `-3%` (`9.70 u/s`) | `+0.19 s` delay / pass | Fixed (`-3%`) |
| **`M.B`** | Mass Belt | `60 u` | `+2%` (`10.20 u/s`) | `-0.12 s` advance / pass | Fixed (`+2%`) |
| **`G.T`** | Gravity Tide | `60 u` | `±1.5%` (`9.85` / `10.15 u/s`) | `+0.09 s` / `-0.09 s` / pass | Flippable (`±`) |
| **`R.B`** | Radiation Belt | `40 u` | `±1%` (`9.90` / `10.10 u/s`) | `+0.04 s` / `-0.04 s` / pass | Flippable (`±`) |

### Functional Requirements

- **FR-1 — 3D Geospatial Grid & Ground Tracks:** Render a 3D Earth with continents, WGS84 `20° × 20°` grid cells, inclined 3D orbital rings, surface nadir ground-track ribbons, and real-time nadir drop lines.
- **FR-2 — Plan-Then-Run Drag-and-Drop:** Allow players to drag perturbation zones from inventory onto any grid cell, move already-placed zones to new cells (with automatic swap on occupied cells), flip polarity (`±`) on `G.T`/`R.B`, or remove zones back to inventory before launching.
- **FR-3 — Deterministic Pre-Run Forecast:** Compute and display static arrival-time deltas ($\Delta t$) and predicted collision/clearance status immediately as zones are placed, moved, or deleted.
- **FR-4 — Uncluttered Surface with `"!"` Popovers:** Keep cards and HUD compact using map abbreviations (`A.D`, `M.B`, `G.T`, `R.B`) while hiding detailed formulas and rule explanations behind top-right `"!"` detail popovers.
- **FR-5 — Non-Destructive Playback Controls:** Provide `▶ RUN` / `⏸ PAUSE` / `▶ RESUME` / `↺ Reset` controls plus `1x`, `5x`, and `15x` fast-forward without losing simulation state on pause.
- **FR-6 — Progressive Multi-Level Campaign & Scoring:** Provide 4 increasingly complex conjunction puzzles, Web Audio API feedback chimes, and persistent per-level high scores in `localStorage`.

### Non-Functional Requirements

- **NFR-1 — Zero-Build Portability:** Runs directly from a standalone `index.html` via ES Module Import Maps (ideal for GitHub Pages static hosting).
- **NFR-2 — Cross-GPU Determinism:** Physics steps are bounded to $\Delta t_{\text{step}} \le 0.05\text{ s}$ so `1x`, `5x`, `15x`, hardware WebGL, and software renderers produce identical collision results.
- **NFR-3 — Automated Engine Verification:** Pure simulation logic is mirrored in `src/sim/puzzleEngine.ts` and verified by `node:test` unit tests (`src/sim/puzzleEngine.test.ts`).

---

## 2. Frontend Layout & Wireframe Sketches

The frontend uses a **100vw × 100vh full-bleed WebGL canvas** (`#viewport-root`) layered beneath pointer-transparent HUD overlays so the 3D Earth remains interactive at all times.

![Orbital Watch Frontend Layout Wireframe](docs/frontend-layout.svg)

### ASCII Layout Sketch (Active Gameplay State)

```text
+------------------------------------------------------------------------------------+
| [Level 1-4 v | Period 0.00/10 [===---] | Forecast: dt 0.00s (!)]   [Grid][Audio][V] |
+------------------------------------------------------------------------------------+
|                                                                                    |
|                         . - ~ ~ ~ - .                                              |
|                     . '   [SAT-1·10.0] ' .     [SAT-2·10.0]                        |
|                    /    [A.D]    20°x20°   \                                       |
|                   |       ( x Node X )      |   <-- Interactive 3D Earth           |
|                    \        [M.B]          /        + OrbitControls + Raycast      |
|                     ' .                 . '                                        |
|                         ' - . _ . - '                                              |
|                                                                                    |
| [Hide HUD [H]]                                           +-----------------------+ |
| +----------------------+-------------------------------+ | t = 0.0 / 360s  dt (!) | |
| | ZONES    Drag    (!) | SATELLITES   Node X @ 12s (!) | | [1x] [5x] [15x] [Clr] | |
| | +--------+ +-------+ | SAT     v     T     Status    | |                       | |
| | |Atmo A.D| |Mass MB| | SAT-1 10.00 36.0s t_col 12.0s | | [   ▶ RUN   ] [↺ Rst] | |
| | |Grav G.T| |Rad  RB| | SAT-2 10.00 36.0s t_col 12.0s | +-----------------------+ |
| | +--------+ +-------+ | [A.D -3% R1·C2 x] [M.B +2% x] |                           |
| +----------------------+-------------------------------+                           |
+------------------------------------------------------------------------------------+
```

---

## 3. Progression, Tasks, Lives, Scoring & Temporal Mechanics

### Game Progression (Difficulty & Complexity Curve)

| Level | Title | Satellites & Altitudes | Core Orbital Mechanism | Why It Is Harder |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Direct Conjunction** | 5 sats (`540–1380 km`) | `SAT-1` & `SAT-2` share `540 km` and intersect at `Node X (0°N, 30°W)` at `t = 12.0 s`. | Teaches exact $t = L / v_{\text{mod}}$ arithmetic; a single `A.D` (`159 km`) is below the `230 km` threshold, requiring paired or opposing zones. |
| **2** | **Pendulum LCM Convergence** | 5 sats (`540–1460 km`) | `SAT-1` ($T = 36.0\text{ s}$) and `SAT-2` ($T = 30.0\text{ s}$) miss early passes, then collide at `Node Y` at `t = 84.0 s` and every $\text{LCM}(36, 30) = 180\text{ s}$. | Shifting one pass is not enough; players must break both the `t = 84.0 s` and `t = 264.0 s` resonances across 10 periods. |
| **3** | **Zeno Pursuit & Cross-Traffic** | 7 sats (all `540 km`) | `SAT-1` (Tortoise, `10.0 u/s`) & `SAT-2` (Achilles, `12.5 u/s`) pursue along the equator while crossing **5 perpendicular polar satellites** (`90°` inc). | `0` single-zone solutions exist; players must layer sequential/graduated zones along the pursuit corridor without creating secondary polar collisions. |
| **4** | **Grand Synodic Crossfire** | 8 sats (all `540 km`) | Coupled dual hazards: `SAT-1/2` direct conjunction (`12.0 s`) + `SAT-3/4` shallow `18°` LCM beat (`54.0 s`) + **4 polar crossers** (`SAT-5..8`). | `0` 1-zone, 2-zone, or 3-zone solutions exist. Attempting a 3-zone shortcut (`M.B` on `SAT-3`) triggers a Period-5 collision (`SAT-4`/`SAT-8` at `t = 169.35 s`). Requires all 4 zones simultaneously. |

### Number of Tasks
- **4 Core Orbital Missions (Levels 1–4)**, each requiring all satellites in the constellation to complete **10 full orbital periods (`360.0 s`)** safely using an inventory of **up to 4 perturbation zones** (`A.D`, `M.B`, `G.T`, `R.B`).

### Number of Lives
- **Zero-Tolerance Single-Attempt Simulation + Unlimited Planning Retries:** Because Orbital Watch is a deterministic astrodynamics puzzle rather than an arcade shooter, any pairwise distance $d \le 230\text{ km}$ immediately triggers a **Mission Failure** modal (`Conjunction Threshold Breached`) paused at the exact impact timestamp with the mathematical $\Delta t$ deficit. Players have unlimited planning retries (`Adjust Zones & Retry` keeps current zones; `Clear & Retry` resets the grid).

### Scoring & High-Score Mechanism
Each completed 10-period run calculates a deterministic **Mission Score** (`computeMissionScore`) and persists per-level and total campaign bests in browser `localStorage` (`orbital_watch_scores_v1`):

$$\text{Score} = (1000 \times \text{Level}) + \big(4 \times \max(0, \text{round}(d_{\min} - 230))\big) + \big(250 \times \max(0, 4 - N_{\text{zones}})\big)$$

- **Difficulty Base:** `1000` (Level 1) up to `4000` (Level 4).
- **Clearance Margin Bonus:** `+4 pts` per kilometer of minimum 3D separation above the `230 km` collision threshold.
- **Zone Parsimony Bonus:** `+250 pts` for each unused perturbation zone slot (rewarding minimal, mathematically optimal placements).
- **High-Score Persistence:** New personal records display a `★` indicator in the Victory Modal alongside the best score for that level.

### Temporal Component & How It Affects Gameplay
1. **10-Period Verification Window (`360.0 s`):** Passing just the first intersection is insufficient—perturbations accumulate across **every subsequent pass** over `10T`, meaning a solution that clears `t = 12.0 s` can still cause a delayed collision at `Period 5` or `Period 8`.
2. **Exact Transit Duration:** Entering a zone triggers an `arcRemainingUnits = L` counter (`60 u` or `40 u`), modifying angular speed strictly during transit and restoring nominal velocity upon exit.
3. **Time Compression (`1x / 5x / 15x`):** Lets the player observe slow orbital alignment at `1x` or rapidly verify all 10 periods at `15x` using fixed physics sub-stepping ($\Delta t_{\text{sub}} \le 0.05\text{ s}$).
4. **Non-Destructive `Pause / Resume`:** Pausing freezes `simSec`, satellite phases, active `arcRemainingUnits` timers, and velocity modifiers in place; resuming continues seamlessly without resetting to `t = 0`.

---

## 4. JavaScript Libraries & Architecture

| Library / API | Version / Source | Role in Orbital Watch |
| :--- | :--- | :--- |
| **Three.js** | `v0.170.0` (jsDelivr ES Module Import Map) | WebGL 3D scene, spherical Earth mesh, PBR metallic/solar satellite assemblies, `20°×20°` spherical patches, orbital tube arcs, raycasting, and atmospheric rim shader. |
| **OrbitControls** | `three/addons/controls/OrbitControls.js` | Smooth 3D camera orbiting & zoom around Earth, dynamically disabled during zone drag-and-drop. |
| **RoomEnvironment** | `three/addons/environments/RoomEnvironment.js` | PMREM environment lighting for metallic foil and solar-panel reflections on the satellites. |
| **Web Audio API** | Native Browser `AudioContext` | Procedural zero-asset synthesizer (`PuzzleAudio`) generating snap, remove, run-start, collision-alert, and level-complete harmonic chimes. |
| **Node `node:test`** | Built-in Node test runner (dev verification) | Runs 11 deterministic unit tests on `src/sim/puzzleEngine.ts` covering kinematics, transit math, pause/resume state preservation, scoring, and all 4 levels. |

> **Why Three.js instead of 2D Leaflet/OpenLayers?**
> Satellite conjunctions occur in **3D Earth-Centered Earth-Fixed (ECEF) space** across intersecting inclined planes (`46°`, `18°`, `90°` polar) and co-altitude shells (`540–1460 km`). Computing true 3D Euclidean separation (`Math.hypot(dx, dy, dz) <= 230 km`) and visualizing sub-satellite nadir lines requires 3D spherical geometry rather than a 2D Mercator projection.

---

## 5. Open Geospatial Datasets & Coordinate Conventions

- **WGS84 Graticule & Grid:** Earth's surface and orbital shell are partitioned into an `18 × 8` equirectangular grid (`20° × 20°` per cell, `80°S–80°N`, `180°W–180°E`), with prime meridian (`0°`) and equator (`0°`) highlighted and labeled at `40°` intervals.
- **Natural Earth–Derived Vector Continents (`CONTINENT_POLYGONS`):** Landmasses are rendered from simplified 15-polygon `[lon, lat]` WGS84 shoreline outlines (modeled after [Natural Earth](https://www.naturalearthdata.com/) 1:110m vector land polygons) onto a `2048 × 1024` equirectangular diffuse canvas plus synchronized `1024 × 512` roughness and bump maps so continents, coastlines, and grid coordinates remain crisp offline and free of external CORS/tile rate limits.
- **TLE/Keplerian Orbital Conventions:** Each satellite's state follows standard open LEO catalog conventions (e.g., [CelesTrak](https://celestrak.org/) GP elements): altitude ($h$ km above $R_\oplus = 6371\text{ km}$), inclination ($i$), right ascension of the ascending node ($\Omega$), and argument of latitude ($u$), converted analytically into 3D ECEF vectors and geodetic `(lat, lon)` sub-satellite coordinates.

---

## 6. Implementation Deep Dive (Event Handlers, Closures & DOM)

### Three Key Event Handlers (`index.html`)

1. **Global Pointer Tracking & Live 3D Preview (`window.addEventListener('pointermove', ...)`):**
   Projects screen pointer coordinates to Normalized Device Coordinates (`pointerNdc`), raycasts against the invisible `pickSphere` (Three.js Layer 2) via `pickEarthGridCell(clientX, clientY)`, updates the floating `#drag-ghost` label, and renders a translucent 3D spherical preview patch + orbital arc segment (`updatePreviewMesh`) over the snapped `R{row}·C{col}` cell in real time.
2. **Capture-Phase Canvas Interception (`renderer.domElement.addEventListener('pointerdown', ..., { capture: true })`):**
   Executes in the **DOM capture phase** *before* `OrbitControls` receives the pointer event. If the player clicks an already-placed perturbation zone cell on the globe during planning mode, it calls `e.stopImmediatePropagation()` and triggers `beginMoveDrag()` so the player drags the zone instead of accidentally rotating Earth.
3. **Global Keyboard Mission Shortcuts (`window.addEventListener('keydown', ...)`):**
   Binds `Space` (Run/Pause toggle), `R` (Reset simulation), `H` (Collapse/Expand HUD dock), `V` (Reset camera view), `G` (Toggle grid lines), `M` (Mute/Unmute Web Audio), `Delete`/`Backspace` (Remove currently selected or hovered zone back to inventory), and `Escape` (Close popovers / disarm template).

*(Additional UI handlers include `dom.btnRun` click for Plan/Run/Pause/Resume state transitions and `dom.levelSelect` `change` for switching Levels 1–4.)*

### How Closures Are Used (`index.html`)

1. **Shared Resource Factory Closure (`createSatelliteFactory(solarTex)`):**
   Creates PBR materials (`goldFoilMat`, `thermalWhiteMat`, `solarMat`) and geometries (`busGeo`, `dishGeo`, `panelGeo`) once in outer scope, returning an inner `buildCompositeSatellite(cfg)` function that closes over those shared GPU buffers when instantiating satellites across Levels 1–4 without duplicating VRAM allocations.
2. **Per-Item Inventory & Placed-Chip Event Closures (`buildZonePalette()` / `renderPlacedZonesList()`):**
   Each loop iteration binds `pointerenter`, `pointerleave`, `pointerdown`, `contextmenu`, and `click` listeners that close over the specific `tpl` (`ZoneTemplate`) or `z` (`PlacedZone`) object and `id`, ensuring dragging, sign-flipping (`±`), inspecting, or deleting always acts on the exact targeted zone.
3. **Contextual Popover Binder (`bindInfoButton(btn, key)`):**
   Closes over both the trigger element `btn` and its metadata `key` (`"mission"`, `"template:atmo-drag"`, `"placed:zone-1"`, etc.), handling hover previews, pinned click toggles, and live formula updates cleanly.
4. **Software-WebGL Frame Synchronization Closure (`afterDraw(cb)`):**
   Captures the `WebGLSync` fence object and `gl` context inside a recursive `poll()` closure so headless/software WebGL environments wait for GPU command completion before scheduling the next frame.

### DOM Interaction (`index.html`)

- **Centralized Element Registry (`dom` object):** Caches references (`getElementById`) to all HUD readouts, buttons, tables, and modals once at startup.
- **Declarative CSS State Machine:** Mutates `document.body.dataset.state` (`title | planning | running | paused | failed | victory`) and `document.body.dataset.level` (`1–4`) to coordinate overlay visibility and panel transitions cleanly via CSS selectors.
- **Dynamic Telemetry & Inventory Rendering:** Builds `#zone-palette`, `#sat-table`, and `#placed-list` dynamically via `document.createElement`, `innerHTML`, and `data-*` attribute queries (`[data-speed-el]`, `[data-status-el]`) to update speeds, active zone badges, and arrival deltas without recreating table rows every frame.
- **3D-to-2D Projected Screen Labels (`#world-labels`):** Projects Three.js world coordinates via `Vector3.project(camera)` and updates `.world-label` DOM nodes (`style.left`, `style.top`, `style.opacity`) with hemisphere culling and HUD dock collision bounds (`maxLabelY`).
- **Accessibility & Viewport-Clamped Popovers:** Updates `aria-pressed` and `aria-expanded` attributes on toggles/`!` triggers and computes `getBoundingClientRect()` bounds inside `positionInfoPopover()` so tooltips never clip off-screen.

---

## 7. Repository Structure & GitHub Pages Deployment

```text
Conjunction-Logic/
├── index.html                   # Standalone zero-build 3D puzzle game (Levels 1–4)
├── README.md                    # Complete GMT458 design & implementation documentation
├── .nojekyll                    # Disables Jekyll processing on GitHub Pages
├── LICENSE                      # MIT License
├── docs/
│   └── frontend-layout.svg      # Frontend layout & HUD architecture wireframe diagram
└── src/sim/
    ├── puzzleEngine.ts          # Pure TypeScript simulation engine (mirrored in index.html)
    └── puzzleEngine.test.ts     # 11 deterministic unit tests via node:test
```

### Deploying to GitHub Pages

1. Push `index.html`, `README.md`, `.nojekyll`, `LICENSE`, and `docs/frontend-layout.svg` to the `main` branch of your GitHub repository.
2. Open **Settings → Pages** in GitHub, choose **Deploy from a branch**, select **`main` / `(root)`**, and save.
3. Access the live application at `https://candagdeviren.github.io/Conjunction-Logic/`.

### Running Local Verification Tests

```bash
npm install
npx tsx --test src/sim/puzzleEngine.test.ts
npm run lint
```

---

## 8. AI Learning Reflection & Interaction Log

- **AI Tool Used:** Google Gemini (AI Studio Build) and claude - While making this game with AI, I learned how to keep code organized. I kept the game logic (speeds, timing and collision checks) separate from the 3D globe and the on-screen panels. I put fixed numbers like the grid size and collision distance at the top of the code. I also wrote zones and levels as simple data, so they're easy to change. I added small tests to check that the calculations stay correct. AI was also a useful partner for sharing ideas: it helped me turn orbital concepts from my courses into game mechanics, balance the levels, find bugs and clean up the project before putting it on GitHub.
- **Conversation / Interaction URL:** 
### What Was Learned

1. **Deterministic Sub-Stepping Across Frame Rates:** Fast-forwarding (`5x`, `15x`) with naive large `dt` steps causes satellites to tunnel across `20°` grid cells. Capping integration sub-steps at $\Delta t \le 0.05\text{ s}$ keeps trajectory math identical across `1x`, `5x`, `15x`, hardware GPUs, and software WebGL (`SwiftShader`).
2. **3D Orbital Kinematics & ECEF Projection:** Modeling circular inclined orbits using orthonormal plane basis vectors ($\mathbf{p}(\Omega), \mathbf{q}(\Omega, i)$) yields exact 3D Euclidean separation checks and seamless sub-satellite `(lat, lon)` mapping.
3. **Non-Blocking UI & Progressive Puzzle Design:** Moving dense telemetry formulas behind contextual `"!"` popovers, separating `Pause/Resume` from `Reset`, and mathematically verifying levels via `node:test` (`LCM` synchronization in Level 2, `Zeno Pursuit + 5 Crossings` in Level 3, and `Grand Synodic Crossfire` in Level 4) eliminates guesswork and ensures every level is provably solvable.

---

## 9. Git Workflow

Development followed incremental commits separating core engine math, 3D rendering, HUD decluttering, level expansions, and verification tests:

```bash
git add index.html README.md .nojekyll LICENSE docs/frontend-layout.svg src/sim/
git commit -m "feat: add Level 4 Grand Synodic Crossfire, scoring, and GMT458 docs"
git push origin main
```
