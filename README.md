# MP06: 1D Nagel-Schreckenberg (NaSch) Traffic Simulation Model

**Course:** Complex Systems / Physics 195 (202627s1)  
**Author:** James Alan Mendoza (`20yy-12345`)

## Overview

This repository contains the Python implementation and simulation outputs for **Machine Problem 06 (MP06)** on the 1D Nagel-Schreckenberg (NaSch) cellular automaton traffic model with periodic boundary conditions.

## Implemented Key Results (KRs)

### Basic KRs
- **KR1 — Pseudocode Implementation & Space-Time Diagram:** Direct implementation of the 1D NaSch rules (acceleration, braking, stochastic randomization, and movement) and space-time visualization at vehicle density $\rho = 0.35$ ($L = 200$, $v_{\max} = 5$, $p = 0.3$).
- **KR2 — Sanity Checks & Fundamental Diagram:** Verification of vehicle conservation and agreement with the exact deterministic limit $J_{\text{exact}}(\rho) = \min(v_{\max}\rho,\; 1-\rho)$ at $p = 0.0$, alongside a density sweep across $\rho \in [0.02, 0.98]$ comparing $p = 0.0$ and $p = 0.3$.
- **KR3 — Proof of Code & Runs:** Full executable Google Colab notebook with embedded outputs and saved figures hosted in this repository.

### Advanced KRs
- **Congestion Order Parameters (KR3/KR4):** Quantification of the fraction of stopped vehicles $n_{\text{stop}}(\rho)$ and jam cluster size distributions $P(s)$ near and above the critical density $\rho_c$.
- **Model Extension — Velocity-Dependent Randomization (VDR):** Implementation of the slow-to-start extension by Barlović et al. (1998), comparing its flow capacity against the single-lane NaSch baseline and demonstrating metastable high-flow states and hysteresis under homogeneous vs. mega-jam initial conditions.

## Repository Contents

- `MP06_NaSch_Traffic_Simulation.ipynb` — Main Google Colab notebook containing all code, sanity checks, and plots.
- `Figure1_KR1_spacetime.png` — Space-time diagrams (occupancy and speed) at $\rho = 0.35$, $p = 0.3$.
- `Figure2_KR2_fundamental_diagram.png` — Fundamental Diagram $J(\rho)$ for $p = 0.0$ (with analytical curve) and $p = 0.3$.
- `Figure3_KR4_congestion.png` — Stopped vehicle fraction $n_{\text{stop}}(\rho)$ and jam cluster size distribution $P(s)$.
- `Figure4_KR4_vdr_extension.png` — Comparison of baseline NaSch vs. VDR model and VDR hysteresis plot.

## How to Run

1. **Google Colab (Recommended):** Open `MP06_NaSch_Traffic_Simulation.ipynb` in this repository and click the **Open in Colab** badge at the top, then select **Runtime → Run all**.
2. **Local Python:** Requires Python 3 with `numpy` and `matplotlib`:
   ```bash
   pip install numpy matplotlib
