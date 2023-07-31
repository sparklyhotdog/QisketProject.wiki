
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
