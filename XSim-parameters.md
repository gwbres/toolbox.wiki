### XSim Parameters

Several types of parameters are available:

```python

    params.append({
        'type': 'parameter',
        'ptype': 'float',
        'key': 'sample_rate',
        'value: 100E6
    })

    params.append({
        'type': 'parameter',
        'ptype': 'bool',
        'key': 'use_tlast',
        'value: 1,
        'help': 'Activate TLAST'
    })
```

The command line interface allows to modify simulation parameters on the fly:

```python
    bench.runCLI()
```

Optionnal information is passed to the CLI by adding an 'help' value to a simulation parameter:

```python
    params.append({
        'type': 'string',
        'ptype': 'bool',
        'key': 'use_tlast',
        'value: 1,
        'help': 'Activate TLAST'
    })
```

Fixed point numbers can be used:
```python
    params.append({
        'type': 'parameter',
        'ptype': 'fixed_point',
        'key': 'data_in',
        'value': 's24.20,
        'help': 'Input data'
    })
```

Simulations parameters range can be constrained:

* maximum number of bits for fixed point numbers
* range [a:b] for integers: use '-inf' and '+inf' for maximum range
* same thing for floating point numbers

Custom formatting to be used when writing HDL can be passed:

```python
    params.append({
        'type': 'parameter',
        'stype': 'float',
        'key': 'sample_rate',
        'formatstr': '{:.3f}',
        ...
    )}
``̀
