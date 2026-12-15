# golpcg: adversarial and collaborative Game of Life for procedural content generation

Prototype and experiments for the BSc (Hons) Computer Science final year project
*Adversarial and Collaborative Game of Life Simulation as an Algorithm for
Procedural Content Generation* (University of West London, supervisor
Dr Malte Ressin).

The project asks whether Conway's Game of Life can generate game assets, both
**level maps** and **textures**, when the grid holds two populations of cells
instead of one:

- **Adversarial GOL:** two populations apply conflicting life-like rules to a
  shared neighbourhood and capture each other's cells.
- **Collaborative GOL:** "builder" cells form structures, "decorator" cells grow
  along their edges, and both steer towards a shared target fill.

Both are compared with standard Conway GOL, an established cave cellular
automaton, a Perlin noise generator and a grammar-based dungeon generator.

![Sample levels from each generator](results/fig_samples.png)

![A GOL level rendered with GOL textures](results/fig_textured_level.png)

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m pytest -q                      # 23 unit tests
python -m experiments.run_experiments   # about 1 minute; rewrites results/
python experiments/architecture_figure.py
```

Every run is seeded, so the metrics in `results/` are reproduced exactly
(timings vary with the machine).

Generate a single map in your own code:

```python
import numpy as np
from golpcg.generators import GENERATORS
from golpcg.tiles import render

tiles = GENERATORS["Adversarial GOL"]((64, 64), np.random.default_rng(1), 0.5)
image = render(tiles, scale=8)   # RGB array; 0 = floor, 1 = wall, 2 = feature
```

## What is in the repository

| Path | Contents |
|---|---|
| `golpcg/ca.py` | Life-like rules, Conway GOL, adversarial and collaborative automata |
| `golpcg/generators.py` | Six level generators with a common `(shape, rng, control)` interface |
| `golpcg/noise.py` | Perlin noise and fBm, written from scratch (noise baseline) |
| `golpcg/grammar.py` | Stochastic grammar dungeon generator (grammar baseline) |
| `golpcg/textures.py` | Seamless GOL textures, noise textures, texture metrics, textured levels |
| `golpcg/metrics.py` | Entropy, pattern entropy, compression, diversity, connectivity, A* playability |
| `experiments/run_experiments.py` | Experiments E1 to E5, statistics, figures, survey images |
| `tests/` | Unit tests (still lifes, oscillators, gliders, A*, generators, metrics) |
| `results/` | Tables (CSV, JSON) and figures from the last run |

## Generators

| Name | Type | Control knob (0 to 1) |
|---|---|---|
| Conway GOL | B3/S23, 30 steps | initial density 0.10 to 0.60 |
| Cave CA | B5678/S45678, 5 steps | initial density 0.35 to 0.55 |
| Adversarial GOL | A: B5678/S45678 vs B: B678/S345678 on shared occupancy, capture margin 3 | density of A 0.20 to 0.30 |
| Collaborative GOL | builders on nA + 0.5 nB, edge decorators, shared target fill | target fill 0.25 to 0.55 |
| Perlin noise | fBm, quantile threshold | wall share 0.30 to 0.60 |
| Grammar | stochastic CFG drawn by a turtle | fewer rooms as it rises |

## Main results (200 maps per generator, 64 x 64)

| Generator | Pattern entropy (bits) | Diversity | Playable | Control (Spearman rho) |
|---|---|---|---|---|
| Conway GOL | 2.39 | 0.23 | 81.0% | 0.29 |
| Cave CA | 2.34 | 0.40 | 47.0% | 0.99 |
| Adversarial GOL | 3.25 | 0.44 | 80.5% | 0.98 |
| Collaborative GOL | 4.45 | 0.61 | 22.0% | 0.93 |
| Perlin noise | 3.46 | 0.57 | 12.0% | 1.00 |
| Grammar | 1.90 | 0.41 | 100% | 0.44 |

Playability depends mostly on wall density; at matched density the
multi-population modes are as playable as, or more playable than, the cave CA.
See the dissertation for the full analysis.

## Licence

MIT, see [LICENSE](LICENSE).
