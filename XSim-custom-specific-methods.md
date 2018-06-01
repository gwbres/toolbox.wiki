### XSim custom/specific methods

It is almost to provide an interface generic enough to cover all possible tests to perform.
Even the test method may depend on the Device Under Test. 

It is possible to pass pointers to custom methods for managing simulation parameters, retrieving simulation results & analyzing simulation results. This way the XSim object can perform dedicated stuff depending on the context.

***
Example 1) dependent output data size based on user specifications:

```python
def custom_pre_hook(xsim):
    din = xsim.searchParamsByKey('data_in') # retrieve user input
    # modify internal parameter based on user specs.
    dout = xsim.modify('data_out', din+2)

def main():
    ...
    xsim = XSimObject(params)
    xsim._customPreDeclareHook = custom_pre_hook(xsim)
    xsim.runCLI()
    xsim.writePackage('package_tb.vhd')
    ...
```

***
Example 2) modify stimulus option

```python
def custom_pre_hook(xsim):
    stimulus = xsim.searchStimulusByKey('sine1') # retrieve stimulus
    # modify internal parameter based on user specs.
    current_size = stimulus.getNumberOfSymbols()
    stimulus.setNumberOfSymbols(current_size*2)
```

***
#### Data parser
Data to be produced by simulator are heavily dependent, a custom method *must be provided*:

```python
def custom_parsing_method():
    d1, d2 = []
    fd = open('results.txt', 'r')
    for line in fd:
        d1.append(float(line))
        d2.append(float(tline))
    fd.close()
    return [d1,d2]

def main():
    ...
    obj = XSimBench(json)
    obj._customDataParsingHook = custom_parsing_method
    ...
```

***
#### Specific test method

Test methods may vary, it is required to pass a custom method, it should return an XSimResult object:
```python
def custom_analysis_method(xsim):
    # XSimResult object should be returned
    result = XSimResult(title='test1')

    # optional data to plot
    x = None
    y = np.random(1024)

    # associated plot settings
    settings = {
        'plot-index': 0, # 1st plot
        'left-label': 'Amplitude', 'left-unit': 'V',
        'bottom-label': 'Sammple', 'bottom-unit': None,
        'logx:' False, 'logy': False',
        'pen': (255,255,0)
    }

    result.addPlotSettings(settings)
    result.addDataSet([x,y])

    x = np.linspace(0, 512, 512)
    y = np.random(512)

    # associated plot settings
    settings = {
        'plot-index': 0, # stacked
        'left-label': 'Amplitude', 'left-unit': 'V',
        'bottom-label': 'Sammple', 'bottom-unit': None,
        'logx:' False, 'logy': False',
        'pen': (255,0,255)
    }

    result.addPlotSettings(settings)
    result.addDataSet([x,y])
    return result

def main():
    ...
    obj = XSimBench(json)
    obj._customAnalysisMethod = custom_analysis_method
    obj.postSimRun()
    ...
```
