# Frontend Components

This page documents the frontend components for the Dark Forest simulation UI, built with Next.js, React Three Fiber (Three.js), Tailwind CSS, and Recharts.

## Pages & Layout

### `layout.tsx`
Root layout for the app. Sets up Geist fonts, global styles, metadata (title, description, manifest), and renders the `Footer` alongside page content.

### `page.tsx`
Login/Register page. A single form that toggles between **SIGN IN** and **REGISTER** modes, calls `api.login()` / `api.register()` from `dataProvider`, sets `authToken` / `authRole` cookies on success, and redirects to `/simulation`.

## Layout Components

### `Header.tsx`
Fixed top navigation bar showing the "DARK FOREST" title, links to `/simulation` and `/theory`, and a **SIGN OUT** button that opens `SignOutModal`. Handles logout via `dataProvider.logout()`, clears the `authToken` cookie, and redirects to `/`.

### `Footer.tsx`
Site footer with project description, a link to the GitHub repository, and a "Built by" credits section listing the four team members' GitHub profiles.

### `Switch.tsx`
Animated toggle (using `framer-motion`) between **SIMULATION** and **THEORY** views, with a sliding white pill indicator.

## 3D Scene Components (React Three Fiber)

### `Galaxy.tsx`
Top-level 3D scene controller. Subscribes to the live simulation WebSocket via `dataProvider` (`onSimulationMessage`, `startSimulation`, `stopSimulation`):

- Buffers incoming `step` messages and plays them back at an adjustable speed (`stepMs`, 50–2000ms slider).
- Locks in planet layout (`initialPlanets`) per iteration, derived from `coord: [row, col]` server data converted to `[col, row]` grid coordinates.
- Computes per-step planet visual states (`transmitting` for broadcasters, `scienceplus` for explorers) and assigns civilization colors from a fixed palette.
- Paints owned/explored cells on the grid via `SolarSystem`'s `setCellColors` / `resetAllCellColors`.
- Renders a legend (civ → color), a loading overlay (spinner until `MIN_BUFFER_TO_PLAY` = 200 steps buffered, then a Play button), and playback controls (play/pause, step counter, speed slider).

### `SolarSystem.tsx`
Renders the 3D grid/scene: stars, planets (via `PlanetDef[]`), a custom non-attenuated `BackgroundStars` starfield, camera controls (`OrbitControls`), and an imperative handle (`SolarSystemHandle`) exposing `setCellColors` and `resetAllCellColors` for coloring grid cells by civilization ownership/exploration.

### `Star.tsx`
Renders a glowing star model (GLTF) with:
- Self-illuminating material (texture used as emissive map).
- A camera-facing (`Billboard`) two-layer radial glow shader (inner corona + soft halo).
- A `pointLight` that illuminates orbiting planets.
- Configurable rotation speed, glow color/size/intensity, and light intensity.

### `Planet.tsx`
Renders a planet model with multiple visual `PlanetState` values: `none`, `transmitting`, `birthplus`, `scienceplus`, `destroy`. Supports loading `.glb`/`.gltf`/`.obj`/`.fbx` models, glow halo effects, and a "destroy" animation that targets another planet via `targetRef`/`targetPosition` and fires `onDestroyed` when complete.

### `PlanetStatesSection.tsx`
Documentation/legend section (used on the Theory page) showing two small preview canvases of a planet in `transmitting` and `scienceplus` states, each with an explanatory description.

## Simulation Controls

### `PPOcontrols.tsx`
Configuration panel for PPO/environment/reward hyperparameters (`ConfigState`: `ppo`, `env`, `rewards`). Provides `SelectInput` (dropdowns for discrete hyperparameters) and `FloatInput` (clamped float text inputs, range [-50, 50], commit on blur/Enter). Applies changes and restarts the simulation via `applyAndRestart` from `dataProvider`. Integrates `LoadSimulationModal` and `SaveSimulationModal`.

### `SaveSimulation.tsx`
Modal for saving the current configuration as a named scenario.
- `toScenarioPayload()` flattens the nested `ConfigState` into the flat snake_case shape required by the backend (`POST /api/scenarios`).
- **SAVE** (`handleUpdate`) — overwrites the currently loaded scenario via `PUT /scenarios/:id`.
- **SAVE AS NEW** (`handleSaveAs`) — creates a new scenario via `POST /scenarios`.
- Shows a read-only "Parameters Snapshot" summary (algorithm, environment, reward weights) before saving.
- Maps `ApiError` cases (unauthorized, timeout, network error) to user-facing messages.

### `LoadSimulation.tsx`
Modal for browsing and loading saved scenarios.
- Paginated list (`PAGE_SIZE = 5`) fetched via `getScenariosByUser`, sorted by `id DESC`.
- Per-scenario actions: **LOAD** (calls `onLoad(config, {id, name})`), **EXPORT** (downloads scenario as JSON), **DELETE** (two-step inline confirmation, calls `deleteScenario`).
- Handles `ApiError` including `401`/unauthorized via `handleUnauthorized()`.

### `SignOutModal.tsx`
Confirmation dialog ("CONFIRM SIGN OUT" / "TERMINATE SESSION") shown before logging the user out, used by `Header.tsx`.

## Metrics & Visualization

### `Graphics.tsx`
Live metrics dashboard (`GraficasContainer`) subscribed to `getSimulationMetricsFeed()` via `useSyncExternalStore`. Renders two Recharts panels:
- **Broadcast Rate / Survivors** — dual-axis line chart.
- **Average Reward / Episode** — area chart with gradient fill.

Data shape is `IterationMetrics` (one object per PPO iteration), with nullable fields for values that may not exist early in training (`mean_episode_return`, `timeToAnnihilation`, etc.). Accepts an optional `data` prop to override the live feed (for tests/storybook).

## Shared Dependencies

All components rely on `../utils/dataProvider` (or `@/utils/dataProvider`) for:
- Authentication (`login`, `register`, `logout`, `handleUnauthorized`)
- Simulation WebSocket (`startSimulation`, `stopSimulation`, `onSimulationMessage`, `closeSimulationSocket`, `applyAndRestart`)
- Scenario CRUD (`getScenariosByUser`, `createScenario`, `updateScenario`, `deleteScenario`, `scenarioToConfig`)
- Error handling (`ApiError` with `isUnauthorized`, `isTimeout`, `isNetworkError`, `code`)
- Metrics feed (`getSimulationMetricsFeed`)