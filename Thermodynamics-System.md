# Thermodynamics System Logic

Dino uses a custom differential heat equation adapted for a grid-based Cellular Automata environment.

## 1. Heat Diffusion Algorithm
Heat is not just swapped; it flows based on **Thermal Conductivity**.
* **Solid-to-Solid:** Heat flows slowly (High resistance).
* **Gas-to-Gas:** Heat flows rapidly (Convection simulation).
* **Gas-to-Solid:** A hybrid approach is used to simulate surface heating (e.g., Hot air heating a Sand block).

To prevent **Numerical Explosion** (infinite temperature spikes), the engine uses a "Safety Clamp" logic that limits the maximum heat transfer rate per frame to `< 1.0` of the total energy.

## 2. Thermal Inertia (Heat Capacity)
The simulation respects the concept that different materials heat up at different rates.
* **Air:** Low thermal mass. Heats up and cools down instantly.
* **Water:** High thermal mass. Takes significant energy to boil.
* **Stone/Wall:** Very high thermal mass. Acts as a heat sink/insulator.
