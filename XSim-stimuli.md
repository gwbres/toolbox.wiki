### XSim stimulus

Several stimulus can be generated through the XSimStimulus object:

* sine waves
* square waves
* ramp signal

The test bench will run through all stimuli by insertion order:

#### Sine waves

Signal model is:

<img src=https://github.com/gwbres/toolbox/blob/master/XSim/images/sine1.png width="630" height="70"></img>

where

<img src=https://github.com/gwbres/toolbox/blob/master/XSim/images/sine2.png width="630" height="80"></img>

&gamma;(t) represents all noise processes, 

&alpha;(t) is the AM modulation, &beta;(t) is the FM modulation and &Omega;(t) is the PM modulation


```python
...
    params.append({
        'type': 'stimulus',
        'stype': 'sinewave':
        'amplitude': 1.0,
        'frequency': 10e6,
        'n-symbols': 1000
    })
```
