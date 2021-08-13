# The Problem

Each detection is assigned to one station. Each station is assigned to a pair of coordinates. However, the station coordinates can change (e.g. the physical location of the station is shifted). In this case, we want to remap the station from one to another, and also replace the coordinates.

Preferably, we should be able to control the duration of this remapping, and this mapping should also be reversible. 

# By the way...

For some stations (e.g. A09), while the files could saved inside a folder (e.g. A09) indicating the station name. However, the SAC files inside could be named something slightly different (e.g. A09g) with an additional character appended. The SAC header for station (KSTNM) also shows the additional character.

Without a thorough wiki to document all these extra characters, I won't really address that problem, but it does exist. 

I'm aware of the following station names:
- A09g
- TS06b


# How to remap:

Create a 

```
# 2020 01
A02 : A54
# 2020 03
GE01 : GN01
GE16 : GN16

```