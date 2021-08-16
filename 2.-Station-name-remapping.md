Scroll down to _Running the Scripts_ to skip the rest of my documentation. 

# The Problem

Each detection is assigned to one station. Each station is assigned to a pair of coordinates. However, the station coordinates can change (e.g. the physical location of the station is shifted). In this case, we want to remap the station from one to another, and also replace the coordinates.

Preferably, we should be able to control the duration of this remapping, and this mapping should also be reversible. 

# By the way...

For some stations (e.g. A09), while the files could saved inside a folder (e.g. A09) indicating the station name. However, the SAC files inside could be named something slightly different (e.g. A09g) with an additional character appended. The SAC header for station (KSTNM) also shows the additional character.

Without a thorough wiki to document all these extra characters, I won't really address that problem, but it does exist. 

I'm aware of the following station names:
- A09g
- TS06b


# How to remap

Create a text file representing the station remapping; currently it's month based but I might restructure it if the inputs change. Indicate the year and month separated by a space (the space in front of the # is not needed).

For each station, the format is ```initial : final ``` (the space is not needed).

```
# 2020 01
A02 : A54
# 2020 03
GE01 : GN01
GE16 : GN16
```

## Limitations

These mappings could have been represented as a matrix operation (which would make it reversible as an orthogonal matrix, it's easy to apply multiple operations). However, since new stations can be created any time to represent new station coordinates, the matrix size may not be the same over time, at which point it's not worth trying to make this work.

# Running the scripts

```SEARCH_FOLDER```: folder to look in
```SEARCH_TERM```: in quotes because I use wildcards to search for all the possible matching files
```MAP_FILE```: the remapping file in the format as described in the section "How to remap"
```STATION_FILE```: a tab separated file with STATION LON LAT
```OUTPUT_SCRIPT```: a place to write the script that writes the SAC headers

## To rewrite SAC files
```python
python remap_station.py -sac -sf SEARCH_FOLDER -st "SEARCH_TERM" -map_file MAP_FILE -station_file STATION_FILE -o OUTPUT_SCRIPT
```

## To rewrite CSV files
```python
python remap_station.py -csv -sf SEARCH_FOLDER -st "SEARCH_TERM" -map_file MAP_FILE -station_file STATION_FILE
```

For CSV files, it will read through the 'station' column and overwrite station names that match the mapping file. It will then rewrite the coordinates using the new station file with an expensive loop.

For SAC files, if the station and time condition is met, it will change the STLA, STLO, and KSTNM headers. Otherwise, it will just change STLA and STLO headers.