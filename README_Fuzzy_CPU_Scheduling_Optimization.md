# Optimization of a Fuzzy-Based CPU Scheduling System

A Computational Intelligence project that explores **Genetic Algorithm (GA)**, **Particle Swarm Optimization (PSO)**, and **Ant Colony Optimization (ACO)** for optimizing a CPU scheduling model based on priority and waiting time.

## Overview

This project is an optimization extension of a fuzzy-based CPU scheduling task. The scheduling model balances two factors:

- Process priority
- Process waiting time

The three optimization algorithms search for a suitable value of **α (alpha)**, which controls the relative weight of normalized priority. The waiting-time weight is `1 − α`.

> **Important scope note:** In this experiment, GA, PSO, and ACO optimize the numerical weight α in a parameterized scheduling score. They do not retrain or replace the original fuzzy membership functions or fuzzy rule base.

## Scheduling Model

The scheduling score is:

```text
S = αP + (1 − α)W
```

Where:

- `P = priority / 10` is normalized process priority.
- `W = min(waiting time / total burst time, 1)` is normalized waiting time.
- `α` is restricted to the range `[0, 1]`.

A higher score gives a ready process a higher preference for the next CPU allocation. The score is recalculated after a process completes.

## Optimization Objective

Each candidate α is evaluated using the objective:

```text
J = average waiting time
    + 0.5 × maximum waiting time
    + weighted completion time
```

Weighted completion time is calculated from process priorities and completion times. **A lower objective value is better.**

The experiment uses eight illustrative processes with fixed arrival times, priorities, and CPU burst times. They are modeled as single-burst, non-preemptive jobs. All three optimizers use the same workload and objective function.

## Optimization Algorithms

### 1. Genetic Algorithm (GA)

- Starts with a population of candidate α values.
- Selects stronger candidates.
- Creates new candidates through averaging (crossover).
- Applies occasional mutation.
- Repeats for a fixed number of generations.

### 2. Particle Swarm Optimization (PSO)

- Represents each candidate α as a particle.
- Updates particle velocity using inertia, personal best, and global best.
- Updates particle positions while keeping them within `[0, 1]`.

### 3. Ant Colony Optimization (ACO)

- Searches a discrete grid of 101 α values between 0 and 1.
- Uses pheromone and heuristic information to guide candidate selection.
- Applies pheromone evaporation and deposits pheromone based on candidate quality.

## Experimental Results

With the fixed random seed (`42`), the report records the following results:

| Algorithm | Best α | Objective J | Average wait | Maximum wait | Weighted completion |
|---|---:|---:|---:|---:|---:|
| GA | 0.4219 | 52.2292 | 16.88 | 28.00 | 21.35 |
| PSO | 0.3745 | 52.2292 | 16.88 | 28.00 | 21.35 |
| ACO | 0.2800 | 52.2292 | 16.88 | 28.00 | 21.35 |

All three algorithms reached the same best objective value and the same schedule in this experiment:

```text
P1 → P5 → P3 → P8 → P2 → P6 → P4 → P7
```

The algorithms returned different α values because multiple values can produce the same process ordering and objective on this workload. Therefore, the selected α is not unique. This single controlled experiment does not establish that one optimizer is universally better than the others.

## Technologies Used

- Python
- NumPy
- Matplotlib
- Python `random` module

## Repository Contents

- `GA_PSO_ACO.ipynb` — Notebook implementing the scheduling simulator, objective function, GA, PSO, ACO, and convergence comparison.
- `CPU_Scheduling_Optimization_Report.pdf` — Project report containing the model, algorithms, flowchart, and experimental comparison.

## Run the Notebook

1. Install Python and Jupyter Notebook, or use Google Colab.
2. Install the required packages:

   ```bash
   pip install numpy matplotlib
   ```

3. Open `GA_PSO_ACO.ipynb`.
4. Run all cells in order.

The notebook runs the three optimizers, prints their selected α values and scheduling metrics, checks waiting-only and priority-only baselines, and generates an optimization convergence plot.

## Limitations and Future Work

The experiment uses one fixed illustrative workload and a piecewise scheduling objective that can contain plateaus: several α values may lead to the same discrete process order. Testing more workloads and repeating experiments with different random seeds would be needed for a stronger statistical comparison.

## Academic Context

**Course:** AI312 – Computational Intelligence  
**Project:** Optimization of a Fuzzy-Based CPU Scheduling System using GA, PSO, and ACO
