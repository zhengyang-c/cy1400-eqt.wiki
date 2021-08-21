# Introduction

The pipeline provided in the [gekko page](https://github.com/zhengyang-c/cy1400-eqt/wiki/0.-How-to-run-EQTransformer-with-gekko) was intended with

The pipeline is summarised as follows. This page will provide the command line arguments for running the following scripts individually:

![Pipeline for running EQTransformer](https://github.com/zhengyang-c/cy1400-eqt/blob/master/assets/pipeline.png)

1) ```sac_to_hdf5.py```
2) ```run_eqt.py```
3) ```merge_csv.py```
4) ```recompute_snr.py```
5) ```plot_eqt.py```
6) ```header_writer.py```


# 1. Creating a HDF5 file