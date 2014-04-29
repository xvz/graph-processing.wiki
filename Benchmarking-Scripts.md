todo

The naming convention for log files is
```
<algorithm>_<graph>_<num-machines>_<mode>_<date-time>[_<machine-num>]_<statistic>.txt
```
where
* `algorithm` can be pagerank, sssp, wcc, mst, dimest, or premizan
* `mode` is system-dependent (todo)
* `statistic` can be time, mem, nbt, cpu, or net

When `statistic` is time, there is no `machine-num`. For all the other statistics, `machine-num` will range from 0 (the master) to `num-machines` (the total number of workers).