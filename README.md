# Fixed-State Measurement of a Two-Qubit circuit Ising Hamiltonian

## Overview
This project demonstrates how expectation values of a simple lattice Hamiltonian can be measured using quantum circuits on a fixed quantum state.

My emphasis in this project was on measurement, operator mapping, and observable reconstruction, which are basic aspects of quantum simulation and quantum experiments.


## Model Hamiltonian
We consider a two-qubit Ising Hamiltonian given by:

$$
H = J Z_1 Z_2 + h (Z_1 + Z_2)
$$

where:
- $Z_i$ are Pauli-Z operators acting on qubit $i$
- $J$ is the interaction strength between the spins
- $h$ is a longitudinal magnetic field


## Quantum State
All measurements are performed on the fixed computational basis state:

$$
|\psi\rangle = |00\rangle
$$

I have not used state optimization, variational ansatz, or time evolution here, but I plan to expand this and add them as well.  
I have just isolated the measurement and operator-level aspects of the problem here.


## Measurement Strategy
The Hamiltonian expectation value is reconstructed from individual Pauli
expectation values:

$$
\langle H \rangle
= J \langle Z_1 Z_2 \rangle
+ h (\langle Z_1 \rangle + \langle Z_2 \rangle)
$$

The following measurements are performed using quantum circuits:
- $\langle Z_1 \rangle$ and $\langle Z_2 \rangle$ via single-qubit Z-basis measurements
- $\langle Z_1 Z_2 \rangle$ via joint measurement in the computational basis

Expectation values are estimated from finite-shot measurement statistics and
combined to obtain $\langle H \rangle$.


## Results and Interpretation
For the state $|00\rangle$:
- $\langle Z_1 \rangle \approx +1$
- $\langle Z_2 \rangle \approx +1$
- $\langle Z_1 Z_2 \rangle \approx +1$

As expected, the measured energy satisfies:
$$
\langle H \rangle \approx J + 2h
$$

within statistical uncertainty (because of finite-shot sampling).


## Notes
- Quantum circuits are constructed using **Qiskit**
- Simulations are run on the **AerSimulator**
- Explicit transpilation and backend execution are used (modern Qiskit workflow)
- Numerical precision is limited by finite measurement shots


## Scope and Intent
This project intentionally avoids:
- Ground-state preparation
- Variational Quantum Eigensolvers (VQE)
- Time evolution or Trotterization

My goal was just to see how lattice Hamiltonians can be probed through quantum-circuit measurements.
