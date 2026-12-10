# BIS LAB

Bio Inspired Systems lab — all 7 programs as Google Colab notebooks, same layout as the A.I. repo (flat `.ipynb` files at the root).

Open any notebook in Colab and run it — each one already has its output saved.

| # | Program | Notebook |
|---|---|---|
| 1 | Genetic Algorithm for Optimization Problems (Duty Doctor Shift Scheduling) | `1WA24CS042_Program1_GeneticAlgorithm.ipynb` |
| 2 | Particle Swarm Optimization for Function Optimization (Iris feature selection) | `1WA24CS042_Program2_ParticleSwarmOptimization.ipynb` |
| 3 | Ant Colony Optimization for the Traveling Salesman Problem | `1WA24CS042_Program3_AntColonyOptimization.ipynb` |
| 4 | Cuckoo Search (CS) | `1WA24CS042_Program4_CuckooSearch.ipynb` |
| 5 | Grey Wolf Optimizer (GWO) — feature selection on Breast Cancer Wisconsin | `1WA24CS042_Program5_GreyWolfOptimizer.ipynb` |
| 6 | Parallel Cellular Algorithms and Programs (minimise f(x) = x²) | `1WA24CS042_Program6_ParallelCellularAlgorithm.ipynb` |
| 7 | Optimization via Gene Expression Algorithms (maximise f(x) = x², 0 < x < 31) | `1WA24CS042_Program7_GeneExpressionAlgorithm.ipynb` |

Each notebook follows the lab manual: aim, implementation steps, then the Python code with its output.

## How the outputs compare with my handwritten notebook

- **Program 1 — exact match:** roster Morning D1, D4 / Evening D2, D5 / Night D3, D6, fitness 1.0.
- **Program 2 — match except fitness:** mask `[0 0 0 1]`, petal width, 96.0%. My fitness prints 0.05, notebook says 0.0505.
- **Program 3 — exact match:** tour `[0, 2, 3, 1, 0]`, distance 24.5.
- **Program 4 — same shape, numbers close:** flat for 2 iterations, drops at iteration 3, then flat. Mine: 0.2940 → 0.0004, best soln 0.0148, fitness 0.0002191. Notebook: 0.340 → 0.3133 → 0.000386, best soln 0.0196526, fitness 0.0003862.
- **Program 5 — accuracies and counts near-exact:** original and optimised accuracy both 92.27%, and mine selects 17 features at the end vs 18 in the notebook (23 at iteration 1 in the notebook, 18 in mine). Fitness stays flat at 0.0773 (notebook: 0.0842 → 0.0826).
- **Program 6 — near-exact:** x = 0.3763, fitness 0.1416 (notebook: 0.375, 0.1406).
- **Program 7 — exact match:** chromosome 11111, x = 31, fitness 961.
