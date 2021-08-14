# Summary of Scripts

N | Script path | Function
--- | --- | ---
A | ```real_postprocessing/collect_latlon.py``` | (1) Joins catalog_sel files from REAL, assigning event IDs in chronological order, (2) Converts joined catalog_sel into a structured JSON for later use, (3) Converts hypoDD output to a .csv catalogue, (4) Filters a given .csv catalogue from (2) with some lat/lon/dep range (5) Joins ```hypophase.dat``` files from REAL output
B | ```real_postprocessing/compile_event_table.py``` | Merges the detection tables (.csv files) from EQTransformer and my filtering pipeline, also adding a column to locate the folder of cut waveform files
C | ```organise_by_event.py``` | Takes the JSON file associating each event to station picks, along with a compiled event table (from EQTransformer), copying waveform files into folders named by the event ID 
D | ```real_preprocess.py``` | Takes in a compiled event table (B), generating for each day, the picks made by every station, for use in REAL

# Preparing REAL output to run with hypoDD

hypoDD tutorial file (very readable): https://pubs.usgs.gov/of/2001/0113/pdf/hypoDD.pdf

REAL documentation (awful to read): https://github.com/Dal-mzhang/REAL/blob/master/REAL_userguide_July2021.pdf

## Steps:

### 1 Collate REAL output using A.5:

```python
python collect_latlon.py -pha -i SEARCH_DIR -o OUTPUT_FILE
```

where ```SEARCH_DIR``` contains all the REAL and Picks folders that are used by REAL, and ```OUTPUT_FILE``` is where you want the phase file to go.

Also, convert the phase information into JSON format:

```python
python collect_latlon.py -json -i PHASE_FILE -o OUTPUT_JSON
```

### 2 Run ```ph2dt```

Edit ph2dt.inp and run ```ph2dt```

### Run ```hypoDD```

Edit hypoDD.inp and run ```hypoDD```

### Collate hypoDD outputs

Use A.3 to convert hypoDD output into a .csv catalogue (so normal human beings can read it):

```python
python collect_latlon.py -reloc -i RELOC_FILE -o OUTPUT_CSV_FILE
```

At this point, you should have a **event catalogue** with hypocentral locations. 

Check that you've already used script B to generate the compiled detections from EQT as well. 
Use script C to compile an event-based catalogue:

```python
python organise_by_event.py EQT_CSV PHASE_JSON RELOC_CSV OUTPUT_FOLDER
```

There isn't a dry-run option, but at least it will not copy the file if it already exists. 

Also, the SAC macro that adjusts the headers of the SAC waveforms is not dynamic; it just subtracts all of the times by the origin time, so I'm not actually sure what will happen if it's run multiple times and I haven't tested it; I assume it will become more negative.

This means that if the organising script fails, you might have to delete the output archive and (first debug and then) try again.

## Other stuff: 

### Plot REAL output on a map
REAL generates a few files in each folder:
1) ```catalog_sel.txt```: Each line contains 1 event with origin time, coordinates and depth, and no. of P/S picks.
2) ```hypolocSA.dat```: Refined location from ```catalog_sel.txt``` by fixing location varying depth, then varying depth fixing location
3) ```hypophase.dat```: File that can be fed into ```ph2dt``` from hypoDD
4) ```phase_sel.txt```: For each event, list out all the phases (P/S) with its travel time and individual phase residual. The numbers seem to be different from ```hypophase.dat``` so I imagine ```hypophase.dat``` is more 'correct'. 

Honestly, I'm not sure which is used for ```hypophase.dat``` since that file is fed into hypoDD, so you'd imagine the 'more accurate' locations with the 'more accurate' travel times + I haven't read the M. Zhang REAL paper THAT carefully but I didn't see much mention.

### To collate all the coordinates from REAL:

```python
python collect_latlon.py -cat -i INPUT_FOLDER -o OUTPUT_CSV -search_file hypo|cat
```
where INPUT_FOLDER is some parent folder; it's a recursive search for the indicated file.

The search file option ```hypo``` represents hypolocSA.dat, while ```cat``` represents catalog_sel.txt for completion.

I use ```hypo``` but default but just included the latter for completion. 

## hypoDD: required files

(Add hypoDD to PATH if not already done so) 

1) station coordinate file (STA / LAT / LON) or some equivalent
2) Collated phase file from A.5
3) Velocity model and v_p/v_s ratio

## Editing ```ph2dt.inp```

Station file and phase file are described as (1) and (2) above. This will output event.sel, dt.ct for use in hypoDD.

## Editing ```hypoDD.inp``` 

1) We're only using the catalogue timings. Edit the lines for dt.ct, event.sel, and the station file. 
2) Configure accordingly (data type selection, event clustering, solution control). Use 2 for LSQR since the problem size is pretty big and I don't think hypoDD has enough memory or something with 2000 or so events.
3) Data Weighting: doesn't really matter if you're only using only catalogue times but the maximum distance probably matters. Set to -9 to ignore. Not too sure what damping does (I think if you increase NITER it'll run more times)
4) Input your 1D velocity model, set CID to 0 so it will relocate all clusters. 
