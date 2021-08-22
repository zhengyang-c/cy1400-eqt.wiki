```
TODO
- Add a table lookup for sac_to_hdf5 writer s.t. it handles partial days as well (currently they're just dropped)
```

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

Follow up to [step 3](https://github.com/zhengyang-c/cy1400-eqt/wiki/0.-How-to-run-EQTransformer-with-gekko#3-generate-station-json) to generate station JSON, along with the SAC_CSVs.

Subsequently, run:

```python
python sac_to_hdf5.py CSV_PATH STATION OUTPUT_FOLDER STATION_JSON [-t]
```

Argument | Description
--- | ---
CSV_PATH | Path to a .csv file produced by ```multi_station.py```, mapping station metadata to the location of the SAC files on disk
STATION | Name of station (One station only) 
OUTPUT_FOLDER | Place to create HDF5 files, which EQTransformer reads in and applies the model on
STATION_JSON | Produced by ```multi_station.py```, storing the station lat/lon info.

## Notes

One issue with ```multi_station.py``` is that it doesn't handle partial days very well, because I want to avoid time overlaps. 

By default, ```multi_station.py``` only considers SAC files with ```000000``` at the back, which indicates that the file starts the beginning of a day. I had to manually add code to handle missing partial day files (these files don't start at 000000 but still run for ~24 hrs).



Another issue is that ```sac_to_hdf5``` only works for ONE station, so if you need to test more than 1 station you'd might as well setup the PBS workflow. 

# 2. Running EQTransformer with a model

```python
python run_eqt.py HDF5_FOLDER MODEL_PATH OUTPUT_FOLDER
```

The arguments are fairly simple, taking in the output of ```sac_to_hdf5``` as output.

Argument | Description
--- | ---
HDF5_FOLDER | The folder specified in the HDF5 creator script
MODEL_PATH | The full path to the EQT model (obtainable from [Mousavi's repo](https://github.com/smousavi05/EQTransformer/tree/master/ModelsAndSampleData))
OUTPUT_FOLDER | The folder in which to write detection outputs

# 3. Merging the EQTransformer outputs



# 4. Computing the P and S SNR 

# 5. Filtering EQTransformer outputs

# 6. Cutting the SAC files

# 7. Writing SAC headers and creating postscript plots

