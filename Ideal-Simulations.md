# Ideal Simulations
These ideal simulations use the Qiskit Aer Simulator "statevector" method option to model the polarization entanglement distribution experiments, which samples measurement outcomes from ideal circuits.
    
These simulations were coded using Jupyter Notebooks for its easy in-line plotting. Qiskit has a Bloch sphere plotting tool and a Statevector class that can display its quantum state in LaTeX using IPython.display. I figured that Jupyter Notebooks would work better than Python files for these simulations to avoid having many Matplotlib windows open.

## Single Qubit Rotation
This script simulates photons in a user-defined state measured with a rotating polarizer. It automatically normalizes the input state and displays the quantum state in LaTeX, as well on the Bloch Sphere. Using the Qisket library, it creates a quantum circuit with a register of 1 qubit, an initialization gate to set the starting state, a rotation gate to simulate the rotating polarizer, and a measurement that measures the qubit and stores the result in a classical bit. The Qiskit QasmSimulator runs this circuit many times (the default number of shots is 1024) and returns the counts of each outcome, 0 or 1. This process is repeated while the rotation angle is set from 0 to $4\pi$. The simulation graphs the number of 0's with respect to the polarizer angle.

## 2 Independent Qubits Rotation
This script simulates 2 qubits with 2 independent states measured through 2 rotating polarizers. Similar to the single qubit rotation script, it automatically normalizes both input states and displays both quantum states in LaTeX, as well on the Bloch Sphere. Using the Qisket library, it creates a quantum circuit with a register of 2 qubits, each with an initialization gate to set the starting state, a rotation gate to simulate the rotating polarizer, and a measurement that measures the qubit and stores the result in a classical bit. The Qiskit QasmSimulator runs this circuit many times (the default number of shots is 1024) and returns the counts of each outcome (00, 01, 10, or 11). This process is repeated while the rotation angle is set from 0 to $4\pi$. The simulation graphs the counts of each outcome with respect to the polarizer angle.

## Entangled Qubits Rotation Protocol
This simulation models a polarization entanglement distribution experiment that involves measuring pairs of entangled photons at different polarization basis states using two polarizers. The signal polarizer is kept in different settings (H, V, D, A) while the other polarizer is rotated from $0$ to $4 \pi$. For each 

This script can account for imperfect source states by representing the quantum state in the form of $\frac{\sqrt{2}}{2} (|00\rangle+e^{\delta i}|11\rangle )$ with a small phase difference $\delta$. We can assess the quality of an entanglement state using the entanglement visibility of the distributed photons. Visibility is defined as $\frac{I_{max}-I_{min}}{I_{max}+I_{min}}$ For a near-perfect entangled source, the minimum counts is close to 0, which makes the visibility a little less than 1. This phase difference does not affect the visibility in the H/V basis, but affects the visibility in the D/A basis. The visibility of the diagonal and anti-diagonal basis is lower than those of the horizontal and vertical.

## Animations

### Bloch Sphere Rotation Animation

### Single Qubit Rotation Animation