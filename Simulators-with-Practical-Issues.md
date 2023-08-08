
These simulations with practical issues model various real-world factors in a fiber-based quantum network, which include imperfect entanglement states from the photon source, optical loss and dispersion in fibers, as well as dark counts and timing jitter in single photon detector. 

<!---
img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/uml_diagram.png" width=50%>
--->

These simulations use a YAML configuration file to store the average count rate, total time, lag between the idler and signal, optical loss, dark count rate, dead time, jitter full width at half maximum, and coincidence interval. Various plotting scripts are also provided in this simulation package which helps to investigate how these factors affect the entanglement quality over different fiber lengths.

Sample config file:
```yaml
lambd: 100000                   # average count rate (counts/second)
total_time: 1                   # (seconds)
delay: 0                        # delay between idler and signal (picoseconds)
loss_signal: 0.1                # probability of not being detected for the signal photons
loss_idler: 0.1                 # probability of not being detected for the idler photons
dark_counts: 1000               # (counts/second)
ambient_light: 100              # (counts/second)
dead_time: 100000               # (picoseconds)
jitter: 100                     # (picoseconds)
coinc_interval: 1000            # (picoseconds)
```
$~$

# The Simulator Class

## Time Tagging
The `generate_timestamps` method generates 2 traces of pseudo timestamps for the signal and idler. The timestamps are stored in `self.timestamps_signal` and `self.timestamps_idler`. If a pair of paths is provided, the timestamps are saved in text files there. 

The time differences follow an exponential distribution, thus the number of events occurring in a given interval of time follows a Poisson distribution. `time_tagger_poisson.py` in the misc directory confirms this with a Q–Q plot.
            
Starting out, each of these timestamps represent the time of arrival of a pair of entangled photons. The distance that each signal photon and the distance that each idler photon is often not be exactly the same, resulting in a time difference between the signal and idler timestamps. 
            
For each entangled photon, there is a chance of not being detected. This optical loss accounts for source efficiency, transmission loss, loss in optical components, and detector efficiency. The simulator rolls random numbers to determine which timestamps to delete.
        
Dark counts from single photon detectors are similar to false positives, where a photon is counted without an incident photon. Ambient light from ceiling lights can leak into optical fibers and also increase the accidental levels. The simulation accounts for both dark counts and ambient light by adding timestamps randomly throughout the total time interval. However, the difference between dark counts and ambient light is that ambient light is affected by loss. Since some ambient light is added somewhere in the middle, not only at the start, ambient light would not have the same loss rate as the original entangled photons, but this simulator uses the same loss rate for the entangled photons and ambient light.
        
Jitter is an increased uncertainty in the arrival time of a detected photon event caused by the intrinsic electronic noise inside a single photon detector. The simulation uses a normal distribution, with the original timestamp as the mean and the given jitter full width at half maximum (FWHM), to numerically adjust the timestamp.
        
A single photon detector goes inactive for a short amount of time after a photon detection event. This period of time is known as the detector dead time. The simulation visits each timestamp and deletes any timestamps within this window of time.


## Coincidence Counting
In experiments, the exact time difference between the idler and signal would not be known. In the simulation, we can still calculate this time difference by computing a cross-correlation between the timestamp data sets. The `cross_corr` method tests a range of time differences and looks for the time difference with the highest number of coincidences within some coincidence interval. The resulting cross-correlation graph of coincidences versus time difference should have a peak at the actual time difference. The coincidences not at this peak are called accidentals; they are photons that are not actually a pair of entangled photons but ones that just happened to arrive around the same time. The probability of this happening should be constant outside of the peak. From the coincidence and accidental counts, `cross_corr` estimates the coincidences per second, accidentals per second, as well as the coincidence to accidental ratio (CAR). For the CAR, the simulation takes the bin with the highest number of coincidences and divides that max value by the average bin value of the accidentals, which is calculated by taking the mean of an interval far away from the center where the peak is.

The `plot_cross_corr` methods displays the cross-correlation graph and saves the figure if a path is provided.

## Example

```python
a = Simulator('config.yaml')

# generate timestamps and save them in a set of text files
a.generate_timestamps(('timestamps_signal.txt', 'timestamps_idler.txt'))
a.cross_corr()
print('Coincidences: ' + str(a.coincidences))
print('Coincidence-to-Accidental Ratio: ' + str(a.car))
print('Coincidences per second: ' + str(a.cps))
print('Accidentals per second: ' + str(a.aps))

# display the cross-correlation plot and save it
a.plot_cross_corr('plots\\cross_correlation_plot.png')
```
Coincidences: 80490

Coincidence-to-Accidental Ratio: 11026.027397260274

Coincidences per second: 80490.0

Accidentals per second: 1636.0

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/cross_correlation_plot.png" width=50%>

## Simulating an optical fiber extension
The `modify_timestamps` static method takes in a set of time tags stored in text files and a YAML configuration file, and simulates extending the fiber cable by adding loss, jitter, dark counts/straylight, and dead time. It saves the resulting time tags in two new text files.

Sample YAML file:
```yaml
loss_signal: 0.1                # probability of not being detected for the signal photons
loss_idler: 0.1                 # probability of not being detected for the idler photons
dark_counts: 10000              # (counts/second)
ambient_light: 0                # (counts/second)
dead_time: 100000               # (picoseconds)
jitter: 100                     # (picoseconds)
```
### Example
```python
# input timestamps: 'timestamps_signal.txt' and 'timestamps_idler.txt'
# output timestamps: 'timestamps_signal1.txt' and 'timestamps_idler1.txt'
modify_timestamps(('timestamps_signal.txt', 'timestamps_idler.txt'), ('timestamps_signal1.txt', 'timestamps_idler1.txt'), 'config1.yaml')
```

<table>
<tr><th> Signal </th><th>Idler</th></tr>
<tr><td>

| Input      | Output          |
|------------|-----------------|
| 3954156    | 3954145         |
| 7496561    | 7496666         |
| 10301215   | 10301185        |
| 22280124   | **17357511**    |
| 29524518   | 22280146        |
| 34488458   | 29524553        |
| _36351052_ | **33412152**    |
| 51743599   | 34488432        |
| 71384174   | 51743671        |
| 79172657   | 71384116        |
|            | 79172582        |

</td><td>

| Input      | Output         |
|------------|----------------|
| 3954156    | 3954216        |
| 7496561    | **5607764**    |
| 10301215   | 7496577        |
| 22280124   | 10301202       |
| 29524518   | **16336308**   |
| 34488458   | 22280117       |
| 36351052   | 29524510       |
| _51743599_ | **33205499**   |
| _71384174_ | 34488462       |
| 79172657   | 36351005       |
|            | 79172582       |

</td></tr> </table>

Only the first few time tags were included. The italicized ones are the deleted time tags, and the boldened ones are the added ones.

$~$
# The Rotation Class
This class simulates a polarization entanglement distribution experiment that involves measuring pairs of entangled photons at different polarization basis states using two polarizers. The signal polarizer is kept in different settings (H, V, D, A) while the other polarizer is rotated from 0 to 2π. The `run` method uses the Qiskit library to calculate the expected photon pair rate at the different bases and the Simulator class to account for optical loss, jitter, dark counts, and dead time. `run` also uses the `alive_bar` progress bar. You'll need to add the `alive_progress` package, which you can find [here](https://pypi.org/project/alive-progress/).

The `plot_correlation` method plots the polarization correlation graph for each of the 4 bases (H, V, D, A). If a path is provided, the figure is saved there. The default plot title is the entangled state. If a specific plot title is provided, the plot is titled that instead.

## Example
```python
# d is the phase difference
d = .25
state = (1 / math.sqrt(2), 0, 0, np.exp(1j * d) / math.sqrt(2))

# the default title expands the complex number into floats
# we set a custom title to keep it in its exponential form

a = Rotation('config.yaml', state, rotations=50)
a.run()
print(a.visibility)
titl = '$\\frac{\sqrt{2}}{2} |00\\rangle+e^{' + str(d) + 'i}|11\\rangle$'
a.plot_correlation('plots\\polarization_correlation.png', titl)
```
[0.9931912809208915, 0.9690691135119136, 1.0, 0.967515342715599]

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/polarization_correlation.png" width=50%>

Note: The reason this graph is so much smoother than the graph from the ideal simulation even though it factors in practical issues is that the number of trials is much larger (100,000 vs 1,024 or 4,096).

$~$
# Plotting Scripts
These plotting scripts investigate how these practical factors, such as ambient light, dark counts, deadtime, jitter, and loss, affect the cross-correlation histograms, the coincidence to accidental ratio (CAR), and the visibility. Each plot is automatically saved with the parameters in the title. For example, a plot named 'λ=11000,𝜏=0,10s,l=0.1,dc=1000,al=0,dt=100000,j=100,ci=1000.png' corresponds with an average count rate of 11000 counts/s, a time delay of 0, an integration time of 10 seconds, a probability of a photon not being detected of 0.1, a dark count rate of 1000 counts/s, an ambient light rate of 0 counts/s, a dead time of 1000000 ps, a jitter FWHM of 100, and a coincidence interval of 1000. There is also an option to not save the figure and only display it.

These plotting scripts use the `alive_bar` progress bar. You'll need to add the `alive_progress` package, which you can find [here](https://pypi.org/project/alive-progress/).


## Cross-correlation histograms
These plotting scripts plot semi-transparent cross-correlation histograms over top of each other. Since these graphs involve overlapping multi-colored histograms, I figured that the number of varying input values would be relatively low. So, the input is in the form of a list of values. There is an option to customize the colors.

### $g^{(2)}$ vs Dark Counts
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/g2/g2_vs_darkcounts/%CE%BB%3D11000%2C%F0%9D%9C%8F%3D0%2C1s%2Cl%3D0.1%2Cal%3D0%2Cdt%3D1000%2Cj%3D100%2Cci%3D10000.png" width=50%>

### $g^{(2)}$ vs Dead Time
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/g2/g2_vs_deadtime/%CE%BB%3D100000%2C%F0%9D%9C%8F%3D0%2C1s%2Cl%3D0.0%2Cdc%3D0%2Cal%3D0%2Cj%3D100%2Cci%3D1000.png" width=50%>

### $g^{(2)}$ vs Jitter
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/g2/g2_vs_jitter/g2_vs_jitter.png" width=50%>

There's an option to add the full width at half maximums for the cross-correlation histograms.

### $g^{(2)}$ vs Loss
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/g2/g2_vs_loss/%CE%BB%3D100000%2C%F0%9D%9C%8F%3D0%2C1s%2Cdc%3D1000%2Cal%3D0%2Cdt%3D1000%2Cj%3D100%2Cci%3D1000.png" width=50%>


## Coincidence to accidental ratio (CAR)
These plotting scripts plot the CAR versus each factor. There are parameters for the starting and stopping values and the number of points.

### CAR vs Ambient Light/Dark Counts
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/car/car_vs_ambientlight/%CE%BB%3D100000%2C%F0%9D%9C%8F%3D0%2C1s%2Cl%3D0.1%2Cdc%3D0%2Cdt%3D0%2Cj%3D100%2Cci%3D1000.png" width=49%> <img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/car/car_vs_darkcounts/%CE%BB%3D100000%2C%F0%9D%9C%8F%3D0%2C1s%2Cl%3D0.1%2Cal%3D0%2Cdt%3D1000%2Cj%3D100%2Cci%3D1000.png" width=49%>

### CAR vs Dead Time
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/car/car_vs_deadtime/%CE%BB%3D100000%2C%F0%9D%9C%8F%3D0%2C1s%2Cl%3D0.1%2Cdc%3D5000%2Cal%3D0%2Cj%3D100%2Cci%3D1000.png" width=50%>

### CAR vs Jitter
<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/car/car_vs_jitter/%CE%BB%3D100000%2C%F0%9D%9C%8F%3D0%2C1s%2Cl%3D0.1%2Cdc%3D1000%2Cal%3D0%2Cdt%3D1000%2Cci%3D1000.png" width=50%>


### CAR vs Loss
There is an option to graph the theoretical curve. 

$$CAR = \frac{C}{A} = \frac{C}{S_1 \cdot S_2 \cdot \tau} = \frac{C}{(O_1 + D_1)(O_2 + D_2)\tau}$$
$$CAR(x) = \frac{C \cdot x}{(O_1 \cdot x + D_1)(O_2 + D_2)\tau}$$
$$CAR(dB) = \frac{C \cdot 10^{-\frac{dB}{10}}}{(O_1 \cdot 10^{-\frac{dB}{10}} + D_1)(O_2 + D_2)\tau}$$

The simulation uses $\lambda$, the average count rate, for $C$, $O_1$, and $O_2$.

At a dark count rate of 5,000 counts/second, the CAR generally decreases as the loss increases. Since dark counts are not impacted by loss and elevate the accidental level, as the loss increases, the coincidence rate decreases more than the accidental rate, which leads to the decrease of the CAR. There is some flaring especially around 10 dB caused by the loss and smaller sample sizes. The gaps seen around the higher losses are because the accidental count returned zero and there was a dividing by zero issue.

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/car/car_vs_loss/car_vs_loss.png" width=50%>


## Visibility
These plotting scripts plot the visibility versus each factor. There are parameters for the starting and stopping values and the number of points. The plots for ambient light, dark counts, dead time, jitter, and loss, aren't that interesting. 

### Visibility vs Phase Difference
In the plot below, the diagonal and anti-diagonal graphs (orange and red) are right on top of each other. When there is a phase difference, the visibility in the diagonal and anti-diagonal bases is reduced. At $\Delta \phi = 0$ and $\pi$, the entangled states are maximally-entangled Bell states, $\phi^+ = \frac{1}{\sqrt{2}}\big(|00\rangle + |11\rangle \big)$ and $\phi^- = \frac{1}{\sqrt{2}}\big(|00\rangle - |11\rangle \big)$ respectively, so the visibility is nearly 1. At $\Delta \phi = \frac{1}{2}\pi$ and $\frac{3}{2}\pi$, the imaginary component is maximized ($\frac{1}{\sqrt{2}}\big(|00\rangle + i|11\rangle \big)$ and $\frac{1}{\sqrt{2}}\big(|00\rangle - i|11\rangle \big)$), so the visibility is close to 0 for the diagonal and anti-diagonal bases.

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/plots/visibility/visibility_vs_phasediff/%CE%BB%3D11000%2C%F0%9D%9C%8F%3D0%2C10s%2Cl%3D0.1%2Cdc%3D1000%2Cal%3D0%2Cdt%3D100000%2Cj%3D100%2Cci%3D1000.png" width=50%>


$~$
# Visualization Plots
This script displays a plot showing the effects of loss, jitter, dark counts, and dead time. It generates a small number of timestamps with exaggerated parameters, and plots them in a makeshift stem plot, which is then displayed and saved in a png file.

<img src="https://github.com/ays-2/QisketProject/blob/master/simulations_with_practical_issues/misc/visualization_plots/time_tagger_plot.png" width=50%>
