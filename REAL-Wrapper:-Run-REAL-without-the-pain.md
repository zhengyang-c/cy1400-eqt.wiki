# Introduction

Expected behaviour: run REAL without the hassle of perl scripts. Allow for automated varying of input parameters. 

Automatically run REAL in parallel with the help of pbs scripts. 

# Usage

**```-r```: REAL binary file**

I've slightly edited the REAL source code on my side such that I can specify the output folder (!).

I will submit a pull request in the near future. Until then...


```-sfp```: REAL station file

Format: every row of the station file has (in multiple lines)
```
LON LAT NET STA CHA ELV
```

I leave CHA as the Z channel (in my case EHZ) such that each station only appears once. There's an example available on the REAL repo.


```-tt```: same format as that used in the REAL repo

haven't figured out how to use my own velocity model because it has to do with obspy and taup which I haven't really looked into

```-dlp```: Text file with a date (YYYYMMDD) on every line which specifies which days you'd like REAL to run on

example:
```
20220101
20220102
```

```-pd```: A folder that contains subfolders with dates e.g. as below, similar to the folder structure included in the REAL example in their repo

```
Example folder structure
----
Pick/
  20220101
  20220102
  20220103
```

```-pbs```: Folder in which to generate the pbs script, whose name is the 'job name'

```-o```: Output folder to create the REAL events for each day. As mentioned above, I've recompiled REAL such that it takes in an output folder. 


## What you see when you ```-h```

```
usage: real_wrapper.py [-h] [-r REAL] [-sfp STATION_FILE_PATH] [-tt TT_PATH]
                       [-pd PICK_DIR_PATH] [-dlp DAY_LIST_PATH]
                       [-pbs PBS_FOLDER] [-nw N_WORKERS] [-o OUTPUT_FOLDER]
                       [-p]
                       job_name

positional arguments:
  job_name

optional arguments:
  -h, --help            show this help message and exit
  -r REAL, --real REAL  Path to REAL binary
  -sfp STATION_FILE_PATH, --station_file_path STATION_FILE_PATH
  -tt TT_PATH, --tt_path TT_PATH
  -pd PICK_DIR_PATH, --pick_dir_path PICK_DIR_PATH
  -dlp DAY_LIST_PATH, --day_list_path DAY_LIST_PATH
  -pbs PBS_FOLDER, --pbs_folder PBS_FOLDER
  -nw N_WORKERS, --n_workers N_WORKERS
  -o OUTPUT_FOLDER, --output_folder OUTPUT_FOLDER
  -p, --parallel        Split file list across multiple jobs, without varying
                        any parameters
```

## Benchmarking Performance

Manually edit section around line 148, which changes the parameters of the REAL input.

To vary parameters (for purposes of benchmarking), edit the dictionary ```vary_params```. Every entry should be from the dictionary ```default_params```. The value of the key will be a list with the values you'd like that parameter to be.


```python
# Example: This will generate a total of 9 (3x3) scripts that will work through the specified day_list file.
vary_params = {
    "gridsearch_horizontal_cellsize_deg": [0.05, 0.10, 0.15],
    "gridsearch_horizontal_range_deg": [1.00, 1.50, 2.00],
}
```

## Running in Parallel

```python
python real_wrapper.py JOB_NAME -p 
```

1. Use ```--N_WORKERS``` or ```-nw``` to set the number of workers

2. By default the wall-time is 80 hours. I intend to add an option to change it. 

3. By default, the position of the REAL binary (or in fact, all of the arguments pointing to a file) are hard coded to work for my machine by default (selfish, I know). Any other user will have to include these arguments. Perhaps this could be achieved via a config file, but that's for later. 


