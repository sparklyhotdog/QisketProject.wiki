These ideal simulations use the Qiskit Aer Simulator "statevector" method option to model the polarization entanglement distribution experiments, which samples measurement outcomes from ideal circuits.
    
These simulations were coded using Jupyter Notebooks for its easy in-line plotting. Qiskit has a Bloch sphere plotting tool and a Statevector class that can display its quantum state in LaTeX using IPython.display. I figured that Jupyter Notebooks would work better than Python files for these simulations to avoid having many Matplotlib windows open.

# Single Qubit Rotation
This script simulates photons in a user-defined state measured with a rotating polarizer. It automatically normalizes the input state and displays the quantum state in LaTeX, as well on the Bloch Sphere. Using the Qisket library, it creates a quantum circuit with a register of 1 qubit, an initialization gate to set the starting state, a rotation gate to simulate the rotating polarizer, and a measurement that measures the qubit and stores the result in a classical bit. 

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/circuit.png">

The Qiskit Aer Simulator runs this circuit many times (the default number of shots is 1024) and returns the counts of each outcome, 0 or 1. This process is repeated while the rotation angle is set from 0 to $4\pi$. The simulation graphs the number of 0's with respect to the polarizer angle.

Here are some sample outputs for the horizontal, vertical, diagonal, and left circular states.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/H_bloch.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/V_bloch.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/P_bloch.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/L_bloch.png" width=24.5%>
<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/H_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/V_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/P_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/L_plot.png" width=24.5%>

$~$

# 2 Independent Qubits Rotation
This script simulates 2 qubits with 2 independent states measured through 2 rotating polarizers. Similar to the single qubit rotation script, it automatically normalizes both input states and displays both quantum states in LaTeX, as well on the Bloch Sphere. Using the Qisket library, it creates a quantum circuit with a register of 2 qubits, each with an initialization gate to set the starting state, a rotation gate to simulate the rotating polarizer, and a measurement that measures the qubit and stores the result in a classical bit. 

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/circuit.png">

The Qiskit Aer Simulator runs this circuit many times (the default number of shots is 1024) and returns the counts of each outcome (00, 01, 10, or 11). This process is repeated while the rotation angle is set from 0 to $2\pi$. The simulation graphs the counts of each outcome with respect to the polarizer angle.

Here are some sample outputs for various pairs of independent states: $|H\rangle \otimes |H\rangle$, $|H\rangle \otimes |D\rangle$, $|L\rangle \otimes |H\rangle$, and $|L\rangle \otimes |R\rangle$.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/HH_plot.png" width=49%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/HP_plot.png" width=49%> 
<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/LH_plot.png" width=49%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/LR_plot.png" width=49%>

$~$

# Entangled Qubits Rotation Protocol
This simulation models a polarization entanglement distribution experiment that involves measuring pairs of entangled photons at different polarization basis states using two polarizers. The signal polarizer is kept in different settings (H, V, D, A) while the other polarizer is rotated from $0$ to $4 \pi$. Using the Qisket library, it creates a quantum circuit with a register of 2 qubits and an initialization gate. Each qubit also has a rotation gate to simulate the rotating polarizer and a measurement that measures the qubit and stores the result in a classical bit.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/circuit.png">

For each of the 4 settings (H, V, D, A), the other polarizer is rotated with each step simulated by the Aer Simulator. The number of 00 outcomes is plotted with respect to the polarizer angle for each basis.


Here are some sample outputs for the 4 maximally entangled two-qubit Bell states: $|\Phi^+\rangle$, $|\Phi^-\rangle$, $|\Psi^+\rangle$, and $|\Psi^-\rangle$.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_phip.png" width=49%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_phim.png" width=49%> 
<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_psip.png" width=49%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_psim.png" width=49%>

$~$

## Imperfect Source States
This script can also account for imperfect source states by representing the quantum state in the form of $\frac {\sqrt {2}}{2} (|00\rangle+e^ {\Delta \phi i}|11\rangle )$ with a small phase difference $\Delta \phi$. We can assess the quality of an entanglement state using the entanglement visibility of the distributed photons. Visibility is defined as $$v=\frac{I_{max}-I_{min}} {I_{max}+I_{min}} $$ For a near-perfect entangled source, the minimum counts is close to 0, which makes the visibility a little less than 1. For a less-perfect entangled source, the minimum counts are higher, which makes the visibility lower. This phase difference does not affect the visibility in the H/V basis but affects the visibility in the D/A basis. The visibility of the diagonal and anti-diagonal basis is lower than those of the horizontal and vertical.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_d%3D5.png" width=49%>

$~$

# Animations

## Bloch Sphere Rotation Animation
This script creates an animation for a quantum state rotating in the Bloch sphere around the cos(φ)x + sin(φ)y axis. It creates each frame using the Qutip library and a rotation matrix and saves them in a folder called `temp_animation_frames`. Then, you can make the gif with `ffmpeg `in the shell. The default frame rate is 25 fps. 

Example shell command:

`ffmpeg -i ideal_simulations/bloch_sphere_rotation_animation/temp_animation_frames/bloch_%d.png title.gif`

`ffmpeg` has some color distortion when it creates the gif. You can see that yellow shadow around the Bloch sphere object and the not entirely white background. I haven't figured out how to remove it yet, but according to some Stack overflow posts, using a palette might fix this.

![](https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/bloch_sphere_rotation_animation/bloch_rotation.gif)

$~$

## Single Qubit Rotation Animation
This script has two parts: `rotation_animation_load.py` and `rotation_animation_run.py`. The graph of counts vs polarizer angle is plotted while the quantum state transitions from a horizontal state to a left circular state. rotation_animation_load.py generates the data and loads it into 2 pickled files, `x_val` and `y_val`. `rotation_animation_run.py` uses `matplotlib.animation` to create the animation. The animation is displayed in a new window and saved in a gif using `Pillow`. The loading and running jobs are separated, because running the simulation on the spot would take too long.

![](https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/single_qubit_rotation_animation/plot.gif)

