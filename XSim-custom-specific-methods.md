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