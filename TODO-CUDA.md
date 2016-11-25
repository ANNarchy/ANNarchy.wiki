* intro/Installation.html : more details on CUDA installation
* add a FAQ + developer manual
* CHANGELOG for 4.6 (started)
* test global function on CUDA devices.
* spiking neurons with mean firing rate on CUDA
* Test global operations (min/max) on synapses CUDA
* continous integration of inputs for spikes
* test multiple targets (NMDA projection in homeostatic_stdp/Ramp.py)
* spikesourcearray
* Extend the section on cuda in Configuration.rst


**TODO long-term**

* global operations at synapse level should be computed over the synapses which actually reach the post neuron, not the whole pre-population. RFmax(pre.r)? pre.max(r)?
* non-linear weighted sums (operation=max) should be made available to CUDA.
* adjust single/double precision for variables/parameters via 'float' and 'double' flag
