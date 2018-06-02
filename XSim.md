## XSim

Generic HDL simulation library

XSim allows to control a generic test bench to perform any time of analysis on HDL code.
Stimuli data is written in HDL into a package file.

### Test bench object

The XSimBench object is a test bench descriptor, it is made of
three types of variables:

* attributes: like libraries, language etc..
* parameters: simulation parameters
* stimuli: a list of stimulus (test signals)

Bench object is built from a list of dictionnaries:

```python
    params = [{'type': 'attribute'}, 'lang': 'vhdl'},]
    params.append({
        'type': 'attribute',
        'library': ('ieee', 'std_logic_1164')
    })
    ...

    bench = XSimBench(params)
    ...
```

It is possible then possible to build a simulation object
from a previously dumped dictionnary:

```python
    fd = open('dump.json', 'r')
    content = fd.read()
    fd.close()
    bench = XSimBench(eval(content))
```

which is quite handy to create default environment setups.

It is possible to dump the dictionnary content directly from the XSimBench object:

```python
    bench = XSimBench(params)
    fd = open('dump.json', 'w')
    fd.write(str(bench))
    fd.close()
```
                      