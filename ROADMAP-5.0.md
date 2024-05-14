# Features to be implemented in 5.0

## Networks as the main interface.

Creating populations and projections at the global level has created a lot of problems (global variables, parallel runs, etc). The new interface will be centered about the `Network` (or `Model`) object, like in pytorch:

```python
net = Network(dt=1.0)
pop = net.add(100, Izhikevich)
proj = net.connect(pop, pop, exc, STDP)
proj.create_sparse(proba=0.1)
net.compile()
net.parallel_run(10, simulate)
```

## Saving / loading of networks

Saving using the numpy methods has created a lot of bugs (ragged lists). We should find a more appropriate format.

## Report: Add a scheme of the network

One could try to add a sketch of the network to the report. This could help to understand the structure of the model better.