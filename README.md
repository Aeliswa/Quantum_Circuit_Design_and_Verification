# Quantum_Circuit_Design_and_Verification
A Qiskit-based quantum circuit design and verification project demonstrating Bell-state preparation, quantum gate optimization, quantitative analysis of gate count and circuit depth, and Statevector-based functional equivalence verification.
Quantum Circuit Design, Optimization and Verification

Overview

This project explores quantum circuit construction, optimization, and functional verification using Python and Qiskit.

The objective is to demonstrate how redundant quantum gates can be eliminated while preserving the functional behavior of a quantum circuit.

Objectives

- Construct basic quantum circuits using Qiskit.
- Implement Bell-state and quantum gate operations.
- Apply quantum circuit optimization using the Qiskit transpiler.
- Compare original and optimized circuits.
- Evaluate gate count and circuit depth.
- Verify functional equivalence using Statevector simulation.

Technologies Used

- Python
- Qiskit
- NumPy
- Google Colab

Implemented Experiments

1. Quantum Circuit Construction

- Bell-state preparation
- Superposition circuit
- Bit-flip circuit

2. Functional Verification

Used Statevector simulation and probability-based checks to verify expected quantum circuit behavior.

3. Quantum Circuit Optimization

Applied Qiskit's transpiler with optimization level 2 to eliminate redundant gate operations.

4. Quantitative Optimization Analysis

Metric| Original| Optimized
Gate Count| 4| 2
Circuit Depth| 4| 2
Functional Equivalence| Verified| Verified

Observed results:

- Gate count reduction: 50%
- Circuit depth reduction: 50%
- Functional equivalence: True

Optimization Method

The experiment includes two consecutive Pauli-X gates acting on the same qubit.

Since:

X × X = I

the two gates cancel each other, allowing the circuit to be simplified without changing its quantum operation.

Repository Structure

Quantum_Circuit_Design_and_Verification/
│
├── Quantum_Circuit_Design_and_Verification.ipynb
├── README.md
└── requirements.txt

How to Run

1. Open the Jupyter notebook using Google Colab.
2. Install the required dependencies.
3. Execute the notebook cells sequentially.
4. Review the circuit diagrams, optimization report, and verification results.

Current Limitations

- Experiments are currently focused on small quantum circuits.
- Optimization uses Qiskit's existing transpiler.
- Hardware-specific constraints and realistic quantum noise have not yet been evaluated.

Future Work

- Benchmark optimization across larger quantum circuits.
- Compare different transpiler optimization levels.
- Investigate hardware-aware quantum circuit optimization.
- Evaluate circuit behavior under quantum noise.
- Explore automated quantum circuit design and verification.

Author

Aeliswa Raju

M.Tech – VLSI and Embedded Systems

Research Interests: Quantum Circuit Design, Hardware Design Automation, Circuit Optimization, and Functional Verification.
