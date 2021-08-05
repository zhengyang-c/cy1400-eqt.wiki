# Summary of Scripts

N | Script path | Function
--- | --- | ---
A | ```collect_latlon.py``` | (1) Joins catalog_sel files from REAL, assigning event IDs in chronological order, (2) Converts joined catalog_sel into a structured JSON for later use, (3) Converts hypoDD output to a .csv catalogue, (4) Filters a given .csv catalogue from (2) with some lat/lon/dep range
B | ```compile_event_table.py``` | Merges the detection tables (.csv files) from EQTransformer and my filtering pipeline, also adding a column to locate the folder of cut waveform files
C | ```organise_by_event.py``` | Takes the JSON file associating each event to station picks, along with a compiled event table (from EQTransformer), copying waveform files into folders named by the event ID 
D | ```real_preprocess.py``` | Takes in a compiled event table (B), generating for each day, the picks made by every station, for use in REAL