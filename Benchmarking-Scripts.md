## Basic Structure
The folders are organized as follows:

| Folders                 | Description                                                              |
|:------------------------|:-------------------------------------------------------------------------|
| `*/benchmark/common/`   | shared scripts sourced by other benchmarking scripts                     | 
| `*/benchmark/datasets/` | `load-file.sh` and [format converters](dataset-formats#format-converters)| 
| `*/benchmark/<system>/` | system-specific scripts (including Hadoop)                               | 
| `*/benchmark/parsers/`  | log checker and log parser                                               | 


| Files                      | Description
|:---------------------------|:---------------------------------------------------------------------------|
| `*/benchmark/init-all.sh`  | initializes slave/worker machines, HDFS, and calls each system's `init.sh` |
| `*/benchmark/bench-all.sh` | runs each system's `benchall.sh` script                                    |


## Common Scripts
The scripts in `*/benchmark/common` do the following...


| Files             | Description |
|:------------------| :--------------------------------------------------------------------------------------------------------------------------- |
| `bench-finish.sh` | completes a run by pulling logs from the worker machines (to the master) and terminating sar/free instances |
| `bench-init.sh`   | starts a run by starting sar/free instances on all machines |
| `cleanup-bench.sh`| terminates sar/free instances on all machines (intended to be used manually, in the event `bench-finish.sh` fails to run) |
| `get-configs.sh`  | contains **configuration settings** for each of the systems: Giraph and GPS max JVM heap size, number of threads per worker, number of workers per machine, etc |
| `get-dirs.sh`     | specifies directories/locations of system folders |
| `ssh-check.sh`    | checks connectability to worker machines |
| `update-hosts.sh` | updates worker machines' hostnames and `/etc/hosts` files. Also updates master's `known_hosts` (TODO: remove?) |


Note: paths in `get-dirs.sh` are only used by the benchmarking scripts. Some systems still expect, e.g., paths in `.bashrc`, so this does not solve system-specific clutter.


## Hadoop Scripts
Hadoop has two scripts:

- `init.sh` generates the required Hadoop config files (masters, slaves, core-site.xml, hdfs-site.xml, mapred-site.xml)
- `restart-hadoop.sh` restarts Hadoop. Specifying 1 as an argument (`restart-hadoop.sh 1`) will cause it to wait until Hadoop is up (i.e., `hadoop dfsadmin -safemode wait`).


## System-specific Scripts
All systems (giraph, gps, graphlab, mizan) have:

| Files | Descriptions |
|:---|:---|
| `benchall.sh` | system-specific batch benching script (only for 4, 8, 16, 32, 64, 128 machines) |
| `<alg>.sh` | where `<alg>` is pagerank, sssp, wcc, mst, or dimest |
| `recompile-<system>.sh` | recompiles the system |

Here, mst is DMST and dimest is diameter estimation. `<alg>.sh` runs a specific algorithm. Look in `benchall.sh` for how it should be used (or try `./<alg>.sh` to get a usage message).


Each system also has its own additional scripts.

Giraph:
- `prtolfinder.sh` finds PageRank tolerance used for GraphLab |
- `kill-java-job.sh` cleans up lingering Java instances on worker machines | 

GPS:
| Files | Descriptions |
|:---|:---|
| `debug-site.sh` | starts GPS's debug monitoring site |
| `disable-dimest-fix.sh` | disables a patch that fixes GPS to run with diameter estimation and recompiles (patch is disabled on the images by default) |
| `enable-dimest-fix.sh` | enables the dimest patch and recompiles GPS |
| `init.sh` | initializes GPS by creating `slaves` and uploading `machine.cfg` to HDFS |
| `start-nodes.sh` | starts GPS master and workers (replaces GPS's `master-scripts/start_gps_nodes.sh`) |
| `stop-nodes.sh` | stops GPS master and workers (replaces GPS's `master-scripts/stop_gps_nodes.sh`) | 

GraphLab:
- `init.sh` initializes GraphLab by creating `machines` file

Mizan:
- `init.sh` initializes Mizan by creating `machines` file
- `premizan.sh` runs Mizan's separate prepartitioner (**MUST** be done before running any algorithms)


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

Logs can be [parsed "interactively"](benchmarking-on-ec2#results-for-completed-runs) and [collectively batch parsed](plotting-results#parsing-the-logs) for raw data (used for plotting).

Additionally, you can also [check for missing logs](benchmarking-on-ec2#log-checker) due to failed runs.

