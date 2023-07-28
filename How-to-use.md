# Ideal Simulations
These ideal simulations use the Qiskit Aer Simulator "statevector" method option to model the polarization entanglement distribution experiments, which samples measurement outcomes from ideal circuits.
    
These simulations were coded using Jupyter Notebooks for its easy in-line plotting. Qiskit has a Bloch sphere plotting tool and a Statevector class that can display its quantum state in LaTeX using IPython.display. I figured that Jupyter Notebooks would work better than Python files for these simulations to avoid having many Matplotlib windows open.

## Single Qubit Rotation
This script simulates photons in a user-defined state measured with a rotating polarizer. It automatically normalizes the input state and displays the quantum state in LaTeX, as well on the Bloch Sphere. Using the Qisket library, it creates a quantum circuit with a register of 1 qubit, an initialization gate to set the starting state, a rotation gate to simulate the rotating polarizer, and a measurement that measures the qubit and stores the result in a classical bit. 

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/circuit.png">

The Qiskit Aer Simulator runs this circuit many times (the default number of shots is 1024) and returns the counts of each outcome, 0 or 1. This process is repeated while the rotation angle is set from 0 to $4\pi$. The simulation graphs the number of 0's with respect to the polarizer angle.

Here are some sample outputs for the horizontal, vertical, diagonal, and left circular states.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/H_bloch.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/V_bloch.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/P_bloch.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/L_bloch.png" width=24.5%>
<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/H_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/V_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/P_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/single_qubit/L_plot.png" width=24.5%>


## 2 Independent Qubits Rotation
This script simulates 2 qubits with 2 independent states measured through 2 rotating polarizers. Similar to the single qubit rotation script, it automatically normalizes both input states and displays both quantum states in LaTeX, as well on the Bloch Sphere. Using the Qisket library, it creates a quantum circuit with a register of 2 qubits, each with an initialization gate to set the starting state, a rotation gate to simulate the rotating polarizer, and a measurement that measures the qubit and stores the result in a classical bit. 

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/circuit.png">

The Qiskit Aer Simulator runs this circuit many times (the default number of shots is 1024) and returns the counts of each outcome (00, 01, 10, or 11). This process is repeated while the rotation angle is set from 0 to $4\pi$. The simulation graphs the counts of each outcome with respect to the polarizer angle.

Here are some sample outputs for various pairs of independent states.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/HH_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/HP_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/LH_plot.png" width=24.5%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/2_ind_qubit/LR_plot.png" width=24.5%>




## Entangled Qubits Rotation Protocol
This simulation models a polarization entanglement distribution experiment that involves measuring pairs of entangled photons at different polarization basis states using two polarizers. The signal polarizer is kept in different settings (H, V, D, A) while the other polarizer is rotated from $0$ to $4 \pi$. Using the Qisket library, it creates a quantum circuit with a register of 2 qubits and an initialization gate. Each qubit also has a rotation gate to simulate the rotating polarizer and a measurement that measures the qubit and stores the result in a classical bit.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/circuit.png">

For each of the 4 settings (H, V, D, A), the other polarizer is rotated with each step simulated by the Aer Simulator. The number of 00 outcomes is plotted with respect to the polarizer angle for each basis.

This script can account for imperfect source states by representing the quantum state in the form of $\frac {\sqrt {2}}{2} (|00\rangle+e^ {\delta i}|11\rangle )$ with a small phase difference $\delta$. We can assess the quality of an entanglement state using the entanglement visibility of the distributed photons. Visibility is defined as $$v=\frac{I_{max}-I_{min}} {I_{max}+I_{min}} $$ For a near-perfect entangled source, the minimum counts is close to 0, which makes the visibility a little less than 1. For a less-perfect entangled source, the minimum counts are higher, which makes the visibility lower. This phase difference does not affect the visibility in the H/V basis but affects the visibility in the D/A basis. The visibility of the diagonal and anti-diagonal basis is lower than those of the horizontal and vertical.

<img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_d%3D0.png" width=49%> <img src="https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/plots/entangled_qubits/polarization_correlation_d%3D5.png" width=49%>



## Animations

### Bloch Sphere Rotation Animation
This script creates an animation for a quantum rotating in the Bloch sphere around the cos(φ)x + sin(φ)y axis. It creates each frame using the Qutip library and a rotation matrix and saves them in a folder called 'temp_animation_frames.' Then, you can make the gif with ffmpeg in the shell. The default frame rate is 25 fps.

Example shell command:

`ffmpeg framerate 10 -i ideal_simulations/bloch_sphere_rotation_animation/temp_animation_frames/bloch_%d.png title.gif`

![](https://github.com/ays-2/QisketProject/blob/master/ideal_simulations/bloch_sphere_rotation_animation/bloch_rotation.gif)

### Single Qubit Rotation Animation

# Simulators with Practical Issues
These simulations with practical issues model various real-world factors in a fiber-based quantum network, which include imperfect entanglement states from the photon source, optical loss and dispersion in fibers, as well as dark counts and timing jitter in single photon detector. 

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/uml_diagram.png" width=50%>

These simulations use a YAML configuration file to store the average count rate, total time, lag between the idler and signal, optical loss, dark count rate, dead time, jitter full width at half maximum, and coincidence interval. Various plotting scripts are also provided in this simulation package which helps to investigate how these factors affect the entanglement quality over different fiber lengths.

Sample config file:
```python
lambd: 100000                   # average count rate (counts/second)
total_time: 1                   # (seconds)
delay: 0                        # delay between idler and signal (picoseconds)
loss_signal: 0.1                # probability of not being detected for the signal photons
loss_idler: 0.1                 # probability of not being detected for the idler photons
dark_counts: 0                  # (counts/second)
ambient_light: 0                # (counts/second)
dead_time: 0                    # (picoseconds)
jitter: 100                     # (picoseconds)
coinc_interval: 1000            # (picoseconds)
```

## The Simulator Class

### Time Tagging
Upon running, this class generates 2 traces of pseudo timestamps for the signal and idler. The time differences follow an exponential distribution, thus the number of events occurring in a given interval of time follows a Poisson distribution. 
            
Starting out, each of these timestamps represent the time of arrival of a pair of entangled photons. The distance that each signal photon and the distance that each idler photon is often not be exactly the same, resulting in a time difference between the signal and idler timestamps. 
            
For each entangled photon, there is a chance of not being detected. This optical loss accounts for source efficiency, transmission loss, loss in optical components, and detector efficiency. The simulator rolls random numbers to determine which timestamps to delete.
        
Dark counts from single photon detectors are similar to false positives, where a photon is counted without an incident photon. Ambient light from ceiling lights can leak into optical fibers and also increase the accidental levels. The simulation accounts for both dark counts and ambient light by adding timestamps randomly throughout the total time interval. However, the difference between dark counts and ambient light is that ambient light is affected by loss. Ambient light would not have the same loss rate as the original entangled photons, because they do not all come from the start of the optical cable. Those that are added in the middle would have a lower loss rate. But, this is difficult to model, so this Simulator uses the same loss rate for the entangled photons and ambient light.
        
Jitter is an increased uncertainty in the arrival time of a detected photon event caused by the intrinsic electronic noise inside a single photon detector. The simulation uses a normal distribution, with the original timestamp as the mean and the given jitter full width at half maximum (FWHM), to numerically adjust the timestamp.
        
A single photon detector goes inactive for a short amount of time after a photon detection event. This period of time is known as the detector dead time. The simulation visits each timestamp and deletes any timestamps within this window of time.

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/misc/visualization_plots/time_tagger_plot.png" width=50%>

See the Visualization Plots section for more information about generating time tagging visualization plots.

### Coincidence Counting
In experiments, the exact time difference between the idler and signal would not be known. In the simulation, we can still calculate this time difference by computing a cross-correlation between the timestamp data sets. We test a range of time differences and look for the time difference with the highest number of coincidences within some coincidence interval. The resulting cross-correlation graph of coincidences versus time difference should have a peak at the actual time difference. The coincidences not at this peak are called accidentals; they are photons that are not actually entangled but just happened to arrive around the same time. The probability of this happening should be constant outside of the peak. From the coincidence and accidental counts, we can estimate the coincidences per second, accidentals per second, as well as the coincidence to accidental ration (CAR).

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/cross_correlation_plot.png" width=50%>

## The Rotation Class

## Plotting Scripts
