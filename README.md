# Jack in a Cup: Dynamics Simulation

A 2D rigid-body simulation of a square jack bouncing inside a cup that is being shaken. The equations of motion are derived symbolically with SymPy and solved numerically, with impacts handled through impact equations.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/LalCelik/Dynamics-Simulation/blob/main/jack_in_cup_simulation.ipynb)

## Overview

- **System:** A cup (a hollow box made of four walls) and a jack (a square), each with 3 degrees of freedom: x, y and θ.
- **Dynamics:** Built with homogeneous transformations and body velocities. Kinetic and potential energy give the Lagrangian, and the Euler-Lagrange equations give the equations of motion.
- **Control:** A PD controller moves the cup along a sine path in x and y and keeps it upright.
- **Impacts:** Each corner of the jack must stay inside the cup walls (16 constraints). When a constraint is hit, the velocities are updated using conservation of momentum and the Hamiltonian.
- **Simulation:** RK4 integration with impact detection, then a Plotly animation.

## Demo

https://github.com/user-attachments/assets/359654b3-e84c-4a63-aad0-f69c3bb873d9

## Files

| File | Description |
| --- | --- |
| `jack_in_cup_simulation.ipynb` | Full derivation, simulation and animation |

## How to Run

Open the notebook in Google Colab using the badge above, or run it locally:

```bash
pip install -r requirements.txt
jupyter notebook jack_in_cup_simulation.ipynb
```

## Tools

Python, SymPy, NumPy, Matplotlib, Plotly
