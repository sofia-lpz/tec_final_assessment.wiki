# Dark Forest — Project Wiki

> Proximal Policy Optimization (PPO) applied to a space-themed simulation. Explore the dark forest of AI training.

---

## Quick Navigation

| Section | Description |
|---|---|
| [Infrastructure](https://github.com/sofia-lpz/tec_final_assessment/wiki/Infrastructure) | Network topology, address space, and cloud architecture |
| [Deployment Handbook](https://github.com/sofia-lpz/tec_final_assessment/wiki/Deployment-Handbook) | Step-by-step setup for all instances and the model server |
| [Backend API Documentation](https://github.com/sofia-lpz/tec_final_assessment/wiki/Backend-API-Documentation) | REST API endpoints, authentication, and request/response schemas |
| [Frontend Components](https://github.com/sofia-lpz/tec_final_assessment/wiki/Frontend-Components) | UI component reference and usage guide |
| [RL Training Engine](https://github.com/sofia-lpz/tec_final_assessment/wiki/RL-Training-Engine) | Reinforcement learning model architecture, training loop, and WebSocket interface |

---

## Architecture Overview

The system is composed of four cloud instances and one physical server, all connected through a private network.

```
User → Nginx (reverse proxy) → Frontend (Next.js)
                             → Backend (Express API)
                             → ML Model (WebSocket, physical server)
```

---

## Built By

- Sofia Moreno Lopez (A01028251) [@sofia-lpz](https://github.com/sofia-lpz)
- Omar Emiliano Sanchez Villegas (A01749975) [@rintintingoesbrrr](https://github.com/rintintingoesbrrr)
- Hector Julian Zarate Ramirez (A01027743) [@HJZR2004](https://github.com/HJZR2004)
- Luis Daniel Filorio Luna (A01028418) [@luisda25](https://github.com/luisda25)