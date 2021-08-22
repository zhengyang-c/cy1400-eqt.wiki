# Background
Google Earth accepts .kml files, which are fancy .xml files that have a lot of metadata.

Thankfully, the library [simplekml](https://simplekml.readthedocs.io/en/latest/) provides a simple and usable Python interface to create .kml files. You can find their documentation [here](https://simplekml.readthedocs.io/en/latest/gettingstarted.html).

The script ```kml_make.py``` (found [here](https://github.com/zhengyang-c/cy1400-eqt/blob/master/kml_make.py)) uses simplekml to convert:

1. Event locations (REAL output, hypoDD output)
1. Station locations (tab, space separated)
1. Simple .xy files without metadata

into .kml files for viewing in Google Earth.

# Usage

```python
python kml_make.py input_file output_file meta_desc [-e [-ft file_type]] [-s] [-xy] 
```

Parameter | Description
--- | ---
input_file | The input ASCII file, fairly self explanatory
output_file | Path to the output .kml file
meta_desc | Usually a string with multiple words to describe in brief some details about the dataset. Quote your strings if there is more than one word!
-e | Flag to process an event file
-ft | For processing event files, it defaults to ```event_csv```, but also supports ```real_hypophase``` and ```hypoDD_loc```. In general, any .csv file with event ID, lat, lon, and depth, is sufficient for ```event_csv```
-s | Flag to process station files
-xy | Flag to process simple .xy files without metadata
