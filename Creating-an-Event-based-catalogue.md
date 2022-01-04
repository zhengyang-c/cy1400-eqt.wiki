
# Making an event-based catalogue: 

```organise_by_event.py``` has been depreciated. 

The travel time functionality has yet to be added.

## Note: for adding travel times to a phase.json file for gridsearch purposes
```python
python organise_by_event.py EQT_CSV PHASE_JSON -tt -oj OUTPUT_JSON -oc OUTPUT_CSV
```



There isn't a dry-run option, but at least it will not copy the file if it already exists. 

Also, the SAC macro that adjusts the headers of the SAC waveforms is not dynamic; it just subtracts all of the times by the origin time, so I'm not actually sure what will happen if it's run multiple times and I haven't tested it; I assume it will become more negative.

This means that if the organising script fails, you might have to delete the output archive and (first debug and then) try again.
