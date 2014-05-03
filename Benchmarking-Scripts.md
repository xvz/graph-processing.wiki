## Log Files
The naming convention for log files is
```
<algorithm>_<graph>_<num-machines>_<mode>_<date-time>[_<num-slaves>]_<stat>.txt
```
where
* `algorithm` can be pagerank, sssp, wcc, mst, dimest, or premizan
* `graph` is the full filename of the graph (e.g., orkut-mst-adj.txt)
* `mode` is [system-dependent](#mode)
* `date-time` is yyyymmdd-hhmmss (e.g., 20140501-123040)
* `stat` can be time, mem, nbt, cpu, or net

When `statistic` is time, there is no `num-slaves`. For all the other statistics, `num-slaves` will range from 0 (the master) to the total number of slave/worker machines. Specifically, mem, cpu, and net are per-second memory/cpu/network  usage, while nbt is content from /proc/net/dev before and after a run.

### mode
`mode` is just a system-specific digit specified as follows:

For Giraph, 0 is byte array, 1 is hashmap.  
For GPS, 0 is none (no optimizations), 1 is LALP, 2 is dynamic migration, 3 is LALP + dynamic.  
For GraphLab, 0 is synchronous, 1 is asynchronous.  
For Mizan, 0 is static, 1 is delayed, 2 is mixed (the latter two do not work). Additionally, for premizan, 1 is hash partitioning while 2 is range partitioning.

### Location and Parsing
All log files are dumped into `~/benchmark/<system>/logs/`.

Logs can be [parsed "interactively"](benchmarking-on-ec2#results-for-completed-runs) and collectively [batch parsed](plotting-results#parsing-the-logs) for raw data (used for plotting).

Additionally, you can also [check for missing logs](benchmarking-on-ec2#general-issues) due to failed runs,

