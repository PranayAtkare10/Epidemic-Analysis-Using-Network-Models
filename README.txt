# Epidemic Analysis: SIR Simulation Modeling

An advanced epidemic simulation tool that models the spread of infectious diseases using a classic SIR (Susceptible, Infected, Recovered) compartmental model frameworks. This project evaluates pathogen transmission behaviors over time across both homogeneous mixing environments and structured complex network topologies.

## Key Features

- Stochastic SIR Implementation: Simulates daily transmission loops using discrete probability fields, dynamic recovery time intervals (5 to 21 days), and automated vital statistics updates (natural aging, mortality thresholds, and dynamic host replacements).
- Network-Based Contact Topology: Evaluates agent-based disease propagation across varying contact distributions:
- Homogeneous Random Networks: Built using the Erdős–Rényi model ($G(n, p)$).
- Small-World Structured Networks: Built using the Watts–Strogatz model to evaluate clustering and localized outbreaks.
- Monte Carlo Execution Loops: Conducts multi-run iterations ($N=100$) to smooth stochastic variations, map confidence tendencies, and visualize standard deviation spreads across 365-day timelines.
- Dynamic Visualizations: Generates comprehensive matplotlib time-series graphs mapping SIR curves alongside structural network renderings localized by agent infection states via `networkx` force-directed layouts.

## Repository Structure

```text
├── Epidemic_Analysis.ipynb   # Core Jupyter Notebook featuring simulation logic & data models
├── requirements.txt         # Package dependencies required to run the environment
└── README.md                # Project documentation and setup guide