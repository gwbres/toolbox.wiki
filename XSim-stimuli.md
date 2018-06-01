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
It is possible to add more options to the stimulus using an *option* subdictionnary:

```python
    params.append({
        'type': 'stimulus',
        'stype': 'sinewave',
        'amplitude': 1.0,
        'frequency: 25e6,
        'n-symbols': 128,
        'options': {
            'addnoise': {'type': 'white', 'density': -180},
            'AM-Tone': {'freq': 10e3, 'power': -10},
        },
    })
```

Modulation tones are specific to sine waves. Power is expressed in [dBc]. Added noise processes
are possible for all available types of stimulus.

#### Square waves

```python
...
    params.append({
        'type': 'stimulus',
        'stype': 'squarewave',
        'amplitude': 1.0,
        'n-cycles': 10,
        'n-symbols': 512,
        'options': {
            'addnoise': {'type': 'pink', 'density': -120},
            'duty': 0.25
        },
    })
...
```

n-cycles is the number of periods in the total stimulus. 
'Duty=0.25' is an optionnal 25% duty cycle (50% is the default value).

#### Ramps

```python
...
    params.append({
        'type': 'stimulus',
        'stype': 'ramp',
        'amplitude': 0.5,
        'n-cycles': 10,
        'n-symbols': 1024,
        'options': {
            'down': True
        },
    })
...
```