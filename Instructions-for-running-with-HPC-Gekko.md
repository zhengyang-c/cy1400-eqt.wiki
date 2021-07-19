# Required files:

(all available in the master branch)


```
config.txt
multi_station.py

node_distributor.py
sac_to_hdf5.py
run_eqt.py
merge_csv.py
recompute_snr.py
filter_csv.py
plot_eqt.py
header_writer.py
```

# Required libraries:

Assumes that EQTransformer is already working.

- EQTransformer (along with tensorflow etc.)
- obspy
- pandas
- numpy
- h5py < 3.0 because tensorflow2 doesn't support h5py version 3.0

The easiest way to install everything is to use ```conda``` to install everything (install EQTransformer first). This is strongly preferred over fighting dependency-hell.

# Configuration

Edit ```config.txt```, specifying the following.

1. Project root: where the directory keeping all the required scripts is
2. Username: since it writes to your scratch disk on HPC, the username is needed to find ```/scratch/$username```
3. Model path: the path to the EQTransformer model, can be obtained from Mousavi's repo for EQTransformer
4. Station JSON:
5. Environment Name: 
6. Project Code

# Using it

