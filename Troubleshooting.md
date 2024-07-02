## Common Errors
### Memory error
```
OSError: [Errno 12] Cannot allocate memory
```

Simply resume specifying the run output directory in your command via 
`-o <PREVIOUS_OUTPUT_DIR>`


### Single-copy gene detection
```
ERROR: could not detect 10 genes present in all genomes with median 2 copy number and less than 2 copy number standard deviation. Manually input focal homology groups.
```

Near single-copy genes were not automatically determined from the dataset. It is recommended to manually input a list of focal homology groups/genes via `-f`.
