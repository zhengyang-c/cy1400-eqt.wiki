# Introduction

The pipeline provided in the [gekko page](https://github.com/zhengyang-c/cy1400-eqt/wiki/0.-How-to-run-EQTransformer-with-gekko) was intended with running large jobs (many stations, many months) that would be infeasible time-wise on a single processor.

However, for running small jobs to test the pipeline, the PBS scripts create quite a bit of overhead. If we just want to check that EQTransformer works, we can use the following scripts to process small datasets. 

The pipeline is summarised as follows, but ```filter_csv.py``` isn't included (I haven't updated the graphic). This page will provide the command line arguments for running the following scripts individually:

![Pipeline for running EQTransformer](https://github.com/zhengyang-c/cy1400-eqt/blob/master/assets/pipeline.png)

1) ```sac_to_hdf5.py```
2) ```run_eqt.py```
3) ```merge_csv.py```
4) ```recompute_snr.py```
5) ```filter_csv.py```
6) ```plot_eqt.py```
7) ```header_writer.py```

# 1. Creating a HDF5 file

## Motivation



## Arguments

At this moment, you have to __first__ use ```multi_station.py``` to generate some files: (1) station json, which EQTransformer uses for station location headers, and (2) SAC CSV, which is a lookup table for a specific station list and duration.



```python
python sac_to_hdf5.py CSV_PATH STATION OUTPUT_FOLDER STATION_JSON [-t]
```

Argument | Description
--- | ---
CSV_PATH | Path to a .csv file with 

## Notes



# 2. Running EQTransformer with a model

# 3. Merging the EQTransformer outputs

# 4. Computing the P and S SNR 

# 5. Filtering EQTransformer outputs

# 6. Cutting the SAC files

# 7. Writing SAC headers and creating postscript plots

