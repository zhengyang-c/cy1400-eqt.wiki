```
TODO
- Add a table lookup for sac_to_hdf5 writer s.t. it handles partial days as well / preventing duplicates
(currently they're just dropped)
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
python sac_to_hdf5.py CSV_PATH STATION OUTPUT_FOLDER STATION_JSON [-t LOG_FILE]
```

Argument | Description
--- | ---
CSV_PATH | Path to a .csv file produced by ```multi_station.py```, mapping station metadata to the location of the SAC files on disk
STATION | Name of station (One station only) 
OUTPUT_FOLDER | Place to create HDF5 files, which EQTransformer reads in and applies the model on
STATION_JSON | Produced by ```multi_station.py```, storing the station lat/lon info.
-t LOG_FILE | Optional argument to print the runtime into a file. 

## Notes

One issue with ```multi_station.py``` is that it doesn't handle partial days very well, because I want to avoid time overlaps. 

By default, ```multi_station.py``` only considers SAC files with ```000000``` at the back, which indicates that the file starts the beginning of a day. I had to manually add code to handle missing partial day files (these files don't start at 000000 but still run for ~24 hrs).



Another issue is that ```sac_to_hdf5``` only works for ONE station, so if you need to test more than 1 station you'd might as well setup the PBS workflow. 

# 2. Running EQTransformer with a model

This uses the EQTransformer library to make predictions. Refer to his paper / repository for what the parameters do. 

```python
python run_eqt.py HDF5_FOLDER MODEL_PATH OUTPUT_FOLDER
```

The arguments are fairly simple, taking in the output of ```sac_to_hdf5``` as output.

Argument | Description
--- | ---
HDF5_FOLDER | The folder specified in the HDF5 creator script
MODEL_PATH | The full path to the EQT model (obtainable from [Mousavi's repo](https://github.com/smousavi05/EQTransformer/tree/master/ModelsAndSampleData))
OUTPUT_FOLDER | The folder in which to write detection outputs
-t LOG_FILE | Optional argument to print the runtime into a file. 

# 3. Merging the EQTransformer outputs

If you did run ```run_eqt.py``` multiple times, the detection files should be merged. EQTransformer produces a .csv file with relevant event metadata. 

This merging combines the .csv files from multiple runs (hopefully they're from the same station / time period, otherwise you don't need this script to merge them)

Usually you will want to use:

```python
python merge_csv.py CSV_FOLDER MERGE_FOLDER OUTPUT_CSV_NAME -csv
```

Argument | Description
--- | ---
CSV_FOLDER | Parent folder containing detection folders from use_eqt.py. Usually it should contain more than one detection folder.
MERGE_FOLDER | The new folder to put all the merged csv files in.
OUTPUT_CSV_NAME | File name to create filtered and raw merged csv. This is NOT a file path, just the root name.
-csv | Flag for do not attempt to move SAC files (previously plotting took place before merging)
-keepPS | Flag to keep all P and S picks (even if it's null pick)
-concat_only | Flag to concat files and output merge_raw only


# 4. Computing the P and S SNR 

From my testing, I don't find the P and S SNR computed by EQTransformer to be reliable, because the numbers I get are somewhat different. 

Before this SNR is computed, I bandpass filter from 1 to 45 Hz, with two corners. I also resample to 100 Hz, since that's the sampling frequency used by EQTransformer.

```python
st.filter('bandpass', freqmin = 1.0, freqmax = 45, corners = 2, zerophase = True)
st.resample(100.0)		
st.detrend('demean')
```

The scheme is to consider the time windows of 1s before and after a P/S pick, and then compute (1) the P/S SNR using the same scheme as Mousavi (2) and also the ratio of the squared sum of amplitudes.

For SNR, I also rescale the number by converting into decibels (10 * log10(x)).

# 5. Filtering EQTransformer outputs

I used an s_snr_threshold, along with having multiple runs agree with each other, as a criteria to screen through picks, because it seemed to work in my testing.

```python
python INPUT_FILE OUTPUT_FILE -s_snr_threshold N -multi N
```

Argument | Description
--- | ---
INPUT_FILE | Input CSV file that was produced by recompute_snr/merge_csv depending on how you are using this
OUTPUT_FILE | Output CSV file after filtering
-s_snr_threshold N | I usually use 8
-multi N | This is the number of times you repeated ```run_eqt.py```.

# 6. Cutting the SAC files

Even though the script name is ```plot_eqt.py``` it doesn't do any plotting. Previous it would use obspy to generate plots, but that was apparently very slow, and it was just faster to use SAC plotting.

To achieve SAC plotting we write bash code to a file, and then execute it.

This creates a folder ```sac_picks``` in the same directory as your input csv file. 

This cuts SAC files into the ```sac_picks``` folder. 

```python
python plot_eqt.py SAC_CSV CSV_FILE
```

Argument | Description
--- | ---
SAC_CSV | SAC_CSV created by ```sac_to_hdf5.py``` (Yes, it makes a reprise so the script can find the original .SAC file and cut from there)
CSV_FILE | csv file with the detections for which you'd like to cut SAC files

# 7. Writing SAC headers and creating postscript plots

```python
python header_writer.py CSV_FILE
```

This is run after the SAC files have been cut into the ```sac_picks``` folder, and writes header info (A for P arrival, T0 for S arrival, F for when EQTransformer thinks the event is over).

Argument | Description
--- | ---
CSV_FILE | csv file with the detections for which you'd like to write SAC headers

