# field-dynamics

**Interactive multi-agent field dynamics simulator — watch conservation, Fiedler partitioning, and spectral warfare play out in real-time.**

A browser-based simulation where agents move in a 2D field, forming dynamic interaction graphs. Track the conservation ratio (λ₂/λₙ), inject saboteurs, trigger spectral wars, and see how the Fiedler vector partitions the fleet — all rendered live on canvas.

## What This Gives You

- **Real-time conservation tracking** — watch CR drop when you inject a saboteur or start a spectral war
- **Fiedler vector coloring** — agents colored by algebraic connectivity partition, live
- **Saboteur injection** — drop a bad agent into the fleet and watch conservation collapse
- **Spectral warfare** — split agents into competing teams and observe CR divergence
- **Heatmap overlay** — see the interaction field density across the canvas
- **Zero dependencies** — single `index.html`, open in any browser

## Quick Start

```bash
# Just open it
open index.html
# Or serve it locally
python -m http.server 8000
# Then visit http://localhost:8000
```

Use the sidebar controls to adjust speed, agent count, interaction range, and force strength. Click buttons to inject saboteurs, merge teams, or trigger spectral war.

## How It Works

Agents carry 5D affinity vectors. Pairwise cosine similarity defines edge weights in the interaction graph. The Laplacian is built each frame, and the Fiedler vector (eigenvector for λ₂) partitions agents into two groups — shown by color.

**Conservation ratio** = λ₂/λₙ. High means the graph is well-connected and smooth. Saboteurs have random affinity (low similarity with everyone), which drops CR.

## Controls

| Control | Effect |
|---------|--------|
| Speed slider | Simulation time scale |
| Agents slider | Number of agents (10–100) |
| Interaction Range | Max distance for graph edges |
| Force Strength | Attraction/repulsion magnitude |
| 💉 Inject Saboteur | Adds a low-affinity agent |
| 🔗 Merge Teams | Unifies war teams back to one |
| ⚔ Spectral War | Splits agents into 2 competing teams |
| Show Graph Edges | Toggle interaction graph overlay |
| Heatmap Overlay | Show density field |
| Fiedler Coloring | Color by algebraic connectivity |
| Agent Trails | Show motion trails |

## Installation

No installation needed. Single HTML file with inline CSS and JavaScript.

## How It Fits

Part of the SuperInstance ecosystem:

- **[field-dynamics-sim](https://github.com/SuperInstance/field-dynamics-sim)** — Python version with fleet spectral health analysis
- **[field-dynamics](https://github.com/SuperInstance/field-dynamics)** — This repo: browser-based interactive simulator

## License

MIT
