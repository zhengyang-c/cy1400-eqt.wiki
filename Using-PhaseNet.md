# Running phasenet:

The conda install seems to work fine, except it doesn't install obspy

If you create your own conda environment and then manually install the packages one by one with pip that would work too

**Remember to install obspy first! it's the most finnicky package**

# Resample SAC files to 100 Hz

PhaseNet seems to be meant for 100 Hz inputs judging from how the timestamps are computed.

(besides PhaseNet throws a warning if it's not 100Hz) 

The .csv output includes the indices, while the json file does not have indices but has the timestamp.

The t0 timestamp in the .csv output seems to be that of the start of the SAC file.

For convenience, just make a copy of the original event archive

```
sac
> r */*SAC
> interpolate delta 0.01
> w over
```

The reason for using overwrite: I use a recursive search in the processing script for PhaseNet, so if I append symbols to the back of the SAC file, it feels a bit arbitrary and would rather just copy and paste the entire data archive. 

Besides, you have to do the SAC interpolation yourself, so if you overwrite your own data that's not related to the script functionality. 

# PhaseNet CSV input

```
input.csv
---
fname,E,N,Z
CI.BOM.2020-10-01T00:00 , CI.BOM.2020-10-01T00:00.HHE.sac , CI.BOM.2020-10-01T00:00.HHN.sac , CI.BOM.2020-10-01T00:00.HHZ.sac
```

what ```fname``` is doesn't really matter, what matters are the 3-component files, which is just the path to the SAC file. This is relative from the ```data_dir``` argument that you feed into ```phasenet/predict.py``` (i.e. it can be something like foo/bar.sac).

This .csv file writing is handled by ```preproc_phasenet.py```

# How to preprocess

```bash
$ python preproc_phasenet.py input_folder output_csv
```
where ```input_folder``` is the folder containing an event-based catalogue, which recursively looks for SAC files inside, and ```output_csv``` is the file that you intend to feed into PhaseNet

# How to post-process PhaseNet output

```bash
$ python parse_phasenet.py input_json input_eqt_csv output_eqt_csv
```

where ```input_eqt_csv``` is known (i.e. you know) that it contains that needed phases, and where ```output_eqt_csv``` has a column for a unique identifier (station + timestamp), the EQT pick times (P and S), and finally two columns for the deltas between PhaseNet picking and EQT picking.

This delta is computed using:

```
phase_net_timestamp - eqt_timestamp
```
