
# (PettingZoo + TorchRL)

This is the multi-agent reinforcement learning core of Dark Forest: a PettingZoo environment where civilizations compete for survival, trained with PPO (IPPO/MAPPO) via TorchRL, and served live to the frontend over WebSocket.

## Concept

Each civilization is an RL agent that manages planets on a grid. Agents choose between exploring, broadcasting their position, colonizing empty/inhabited planets, or destroying planets. Broadcasting reveals a civilization's location to others — the "dark forest" tension: staying hidden is safe, but signaling can be necessary for science gains and reveals you to potential attackers.

## File Overview

| File | Purpose |
|---|---|
| `env.py` | PettingZoo `ParallelEnv` — grid world, observations, actions, rewards, termination |
| `Civilizations.py` | `Civilization` class — per-agent state and action effects |
| `Planets.py` | `Planet` class — minimal planet data (coord, resources, owner, destroyed) |
| `rewards.py` | Game constants and default reward weights |
| `config.py` | CLI argument parsing and config resolution (env + PPO hyperparameters) |
| `train.py` | PPO training loop (TorchRL), model building, episode recording |
| `stopper.py` | "Dark forest" early-stopping criteria (silence / extermination) |
| `utils.py` | Small `nn.Module` helpers (`ObsFlatten`, `MaskSanitize`) |
| `vizWebsocket.py` | WebSocket server that runs training and streams live state to the frontend |

## Environment (`env.py`)

`DarkForestParallelEnv` is a PettingZoo `ParallelEnv`:

- **Grid**: `width × height` cells, `initial_planets` placed randomly, one civilization spawns per home planet.
- **Observation** (`spaces.Dict`):
  - `map`: `(C, H, W)` float array with 6 channels — explored, empty planet, self-owned, enemy-owned, destroyed, resources.
  - `self`: 5-value vector — science, resources, planets owned, exploration radius, civilizations known.
  - `action_mask`: binary mask over the full discrete action space.
- **Actions**: `Discrete(N_NONTARGETED + N_TARGETED_TYPES * n_cells)`
  - `0` = explore, `1` = broadcast (non-targeted)
  - Remaining actions are per-cell: colonize empty, destroy, colonize inhabited.
- **Step logic**: agents act in random order each step; rewards combine action outcomes, science deltas, survival bonus, and a destruction penalty. Episode ends when ≤1 civilization survives (`last_civ`) or `max_steps` is reached.
- **State**: global state vector (for centralized/MAPPO critic) combining a multi-channel ownership map and per-agent stats.

## Civilizations (`Civilizations.py`)

`Civilization` holds per-agent state and implements game actions:

- `update()` — harvests resources from owned planets, accrues passive science; dies (`alive=False`) if it owns no planets.
- `explore()` — expands `explored_cells` within `exploration_radius` (grows with science via `SCIENCE_PER_RANGE`), gains science per newly explored cell.
- `broadcast_position()` — reveals this civ to all others (`known_civilizations`), gains science per civilization newly reached.
- `colonize_empty_planet(coord)` — claims an explored, empty, unowned planet (costs `COLONIZE_COST`).
- `destroy_planet(coord)` — destroys any explored planet (costs `DESTROY_COST`); wipes the former owner if it was their last planet.
- `colonize_inhabited_planet(coord)` — "first strike" takeover of an enemy planet (costs `CONQUER_COST`), stealing a fraction of their science (`CONQUER_SCIENCE_FRACTION`).

## Game Constants (`rewards.py`)

Costs: `COLONIZE_COST=50`, `CONQUER_COST=100`, `DESTROY_COST=150`. Science rates: per explored cell, per broadcast contact, per owned planet per step, plus `SCIENCE_PER_RANGE=30` (science needed per +1 exploration radius). Planet resources are randomized between `MIN_PLANET_RESOURCES=50` and `MAX_PLANET_RESOURCES=200`.

Default reward weights (`dict_reward_weights`), overridable via `--reward key=value`:

| Key | Default | Meaning |
|---|---|---|
| `explore` | 0.1 | per newly explored cell |
| `broadcast` | 0.1 | per civ that newly hears the broadcast |
| `survive` | 0.1 | per step alive |
| `science` | 0.01 | per unit change in science |
| `colonize` | 1.0 | successful empty colonization |
| `conquer` | 3.0 | successful hostile takeover |
| `destroy` | 3.0 | successful planet destruction |
| `destroyed` | 10.0 | penalty if this civ is wiped |
| `win` | 50.0 | bonus for being the sole survivor |
| `invalid` | 0.0 | penalty for a masked-out (invalid) action |

## Configuration (`config.py`)

`get_config()` parses CLI args and returns a resolved `args` namespace, covering:

- **Run/env setup**: `--seed`, `--run-name`, `--device` (auto-detects CUDA), `--num-envs`, `--names` (defines agents/civilizations), `--width`, `--height`, `--initial-planets`, `--max-steps`, `--harvest-rate`, `--initial-resources`, `--reward` (key=value overrides).
- **PPO hyperparameters**: `--total-timesteps`, `--learning-rate`, `--anneal-lr`, `--num-steps`, `--gamma`, `--gae-lambda`, `--num-minibatches`, `--update-epochs`, `--clip-coef`, `--ent-coef`, `--vf-coef`, `--max-grad-norm`, `--norm-adv`, `--target-kl`, `--hidden-dim`, `--critic` (`independent`=IPPO or `centralized`=MAPPO).
- **Dark-forest stopper**: `--stop-mode` (`silence`/`extermination`/`either`/`off`), `--min-iters`, `--silence-threshold`, `--silence-patience`, `--broadcast-peak-threshold`, `--silence-rel-drop`, `--annihilation-threshold`, `--ema-beta`.
- **Recording**: `--record-every`, `--record-episodes`, `--record-deterministic`.

`seed_everything(args)` seeds Python, NumPy, and Torch RNGs.

## Training (`train.py`)

Builds the TorchRL pipeline and runs PPO:

- `make_base_env()` / `make_torchrl_env()` — wraps `DarkForestParallelEnv` in `PettingZooWrapper` (all agents in one group), batches `num_envs` parallel envs, adds `RewardSum` and `StepCounter` transforms.
- `build_models()` — builds a shared-parameter `MultiAgentMLP` actor (`MaskedCategorical` policy honoring the action mask) and critic (independent per-agent for IPPO, or centralized for MAPPO based on `--critic`).
- **Main loop**: for each PPO iteration — collects rollouts via `SyncDataCollector`, computes GAE advantages (masking dead/padded agents), runs `update_epochs` of minibatch `ClipPPOLoss` updates with gradient clipping, tracks broadcast rate / episode returns / survivor counts, checks `DarkForestStopper` for early stopping, and optionally records a replay episode every `--record-every` iterations.
- Saves a checkpoint (`checkpoint.pt` with policy/critic state dicts) and final replay episodes (`render/final_epXX.json`) at the end.
- `record_episode()` / `record_episode_stream()` — run the policy on a fresh env for one episode and emit/save per-step snapshots (planets, civilizations, decoded actions, rewards) for the visualizer.

## Early Stopping (`stopper.py`)

`DarkForestStopper` tracks an EMA of the broadcast rate and a rolling window of annihilation outcomes:

- **`silence`** — stops when the broadcast-rate EMA, after peaking above `broadcast_peak_threshold`, drops below `silence_threshold` (or to `silence_rel_drop` of its peak) for `silence_patience` consecutive iterations.
- **`extermination`** — stops when the annihilation rate over the last 50 tracked episodes exceeds `annihilation_threshold`.
- **`either`** — stops on whichever triggers first.
- **`off`** — disabled; training runs for the full `--total-timesteps`.

Stopping only takes effect after `--min-iters` iterations.

## Utils (`utils.py`)

- `ObsFlatten` — flattens the `map` and `self` observation tensors into a single feature vector for the MLP.
- `MaskSanitize` — ensures every agent's action mask has at least one legal action (defaults dead/padded agents to action `0`) so `MaskedCategorical` stays numerically valid.

## WebSocket Server (`vizWebsocket.py`)

Runs `python vizWebsocket.py [--host 0.0.0.0] [--port 8765]` to expose training over WebSocket for the frontend.

**Client → server:**
- `{"cmd": "start", "config": {...}}` — any `train.py`/`config.py` arg (underscores) plus:
  - `stream_every` (int, default 1) — stream a full replay episode every N iterations.
  - `max_iterations` (int) — stop after this many iterations.
- `{"cmd": "stop"}` — abort the current run.

**Server → client message types:**

| Type | Contents |
|---|---|
| `started` | resolved config, grid dimensions, agent names |
| `step` | one simulation step — full planets/civilizations/actions/rewards state |
| `episode` | summary after a replay episode: length, survivors, annihilation, `first_broadcast_step`, `time_to_annihilation` |
| `iteration` | PPO stats — broadcast rate, losses, entropy, KL, survivors, learning rate, stopper state |
| `done` | training finished (naturally or via stopper) |
| `stopped` | aborted via `"stop"` |
| `error` | invalid config/JSON or unexpected exception |

Each connection gets its own `Session`, which runs training on a background thread and forwards emitted messages to the client via an async queue. Only one run per session at a time.

## Dependencies (`requirements.txt`)

Key packages: `torch` 2.12, `torchrl` 0.13, `tensordict` 0.13, `gymnasium` 1.3, `pettingzoo` 1.26, plus CUDA 13 libraries for GPU training, `numpy`, `websockets` (used by `vizWebsocket.py`), and `orjson`.
```

Want this added to the wiki sidebar alongside the other pages?