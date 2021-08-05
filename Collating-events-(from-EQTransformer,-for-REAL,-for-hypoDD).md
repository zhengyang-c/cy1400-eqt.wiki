# Summary of Scripts

N | Script path | Function
--- | --- | ---
A | ```collect_latlon.py``` | (1) Joins catalog_sel files from REAL, assigning event IDs in chronological order, (2) Converts joined catalog_sel into a structured JSON for later use, (3) Converts hypoDD output to a .csv catalogue, (4) Filters a given .csv catalogue from (2) with some lat/lon/dep range (5) Joins ```hypophase.dat``` files from REAL output
B | ```compile_event_table.py``` | Merges the detection tables (.csv files) from EQTransformer and my filtering pipeline, also adding a column to locate the folder of cut waveform files
C | ```organise_by_event.py``` | Takes the JSON file associating each event to station picks, along with a compiled event table (from EQTransformer), copying waveform files into folders named by the event ID 
D | ```real_preprocess.py``` | Takes in a compiled event table (B), generating for each day, the picks made by every station, for use in REAL

# Preparing REAL output to run with hypoDD

hypoDD tutorial file (readable):
REAL documentation (awful): 

(Add hypoDD to PATH if not already done so) 

## Required files:

1) station coordinate file (STA / LAT / LON) or some equivalent
2) Collated phase file from A.5
3) Velocity model and v_p/v_s ratio

## Editing ```ph2dt.inp```

Station file and phase file are described as (1) and (2) above. This will output event.sel, dt.ct for use in hypoDD.

## Editing ```hypoDD.inp``` 

1) We're only using the catalogue timings. Edit the lines for dt.ct, event.sel, and the station file. 
2) Configure accordingly (data type selection, event clustering, solution control). Use 2 for LSQR since the problem size is pretty big and I don't think hypoDD has enough memory or something with 2000 or so events.
3) Data Weighting: doesn't really matter if you're only using only catalogue times but the maximum distance probably matters. Set to -9 to ignore. 
