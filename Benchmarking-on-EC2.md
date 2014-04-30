### Contents
* [Running Benchmarks](#running-benchmarks)
* [Monitoring Experiments](#monitoring-experiments)
* [Dealing with Failures](#dealing-with-failures)
* [Grabbing Results](#grabbing-results)

## Running Benchmarks
#### Initialization
1. Connect to the master using `*/ec2/ssh-master.sh`.

2. Run `~/benchmark/common/ssh-check.sh` to ensure all the worker machines are connectable.

   Note: Sometimes one or two machines will crap out. Either wait a while or terminate them and replace them with new spot instances (see [Manual Setup](setting-up-ec2#manual-setup)). Given the worker machine's name (e.g., cw10), look up its private IP in the master's `/etc/hosts` and use it to filter for the instance in the [EC2 console](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:). When the replacement instances are up and running, run `*/ec2/gen-hosts.sh` on your local machine or update their private IPs manually in `/etc/hosts` on the master.

2. On the master, execute `~/benchmark/init-all.sh`. (Ignore the "unable to resolve host" messages.)

   Note: If something goes wrong, just run `init-all.sh` again: it cleans things up before each run.

3. On the master, execute `~/benchmark/datasets/load-files.sh` to load the datasets to HDFS.

   **Note 1**: We *strongly* recommend running this in a [screen](https://www.gnu.org/software/screen/) so that it continues even if the ssh connection is killed. Start or resume a screen using `screen -R` and detach from it using `Ctrl+a d`. If your screen is attached to another ssh session, detach it using `screen -d`.

   **Note 2**: EBS volumes suffer from a first read/write penalty, so it may be worthwhile to dump the larger datasets before loading them to HDFS: e.g., `cat ~/datasets/uk0705-adj.txt > /dev/null`. If `sudo iotop` reports reads of >50MB/s, then there's no need to do this.

#### Recompiling Systems (Optional)
If the source code for any of the systems is changed on the master, simply run the `~/benchmark/<system>/recompile-<system>.sh` to recompile it. For example, `~/benchmark/giraph/recompile-giraph.sh`. This will recompile the system and copy the necessary binaries over to all workers.

**Note 1**: t1.micro instances do not have enough memory to compile the systems. Use at least m1.medium.

**Note 2**: Giraph's recompile script only recompiles giraph-examples. If something is changed for giraph-core (i.e., anything in `~/giraph-1.0.0/giraph-core/`) modify `recompile-giraph.sh` to have `-pl giraph-core, giraph-examples`.

#### Run the Experiments
Run `~/benchmark/bench-all.sh` to run all the experiments. Definitely run this in a screen!

## Monitoring Experiments
#### Monitoring Giraph and GPS
Grab the public IP (or public DNS) address for the master machine of interest. This can be done on the master via `curl http://instance-data/latest/meta-data/public-ipv4`, or by filtering for the master in the EC2 console by its name (e.g., cw0).

The Hadoop web interface (for Giraph) is at `http://<public-ip>:50030`.  
The GPS web interface is at `http://<public-ip>:8888/monitoring.html`.

#### Results for Completed Runs
To quickly look at the time, memory, and network stats for a run that has completed, use `~/benchmark/parsers/batch-parser.py <time-log-files>`. For example, `./batch-parser.py ~/benchmark/giraph/logs/wcc*time.txt` will parse the logs for all completed runs on Giraph for WCC.

For the naming convention of the log files, see [Benchmarking Scripts](benchmarking-scripts).

## Dealing with Failures
System failures can and will happen. Here's a list of the quirks and what to do. Don't panic!

#### General Issues
All benchmarking scripts use `~/benchmark/common/bench-init.sh` before running a system and `~/benchmark/common/bench-finish.sh` after the run completes. These start the `sar` and `free` instances on the master and worker machines.

If a run on any system is cancelled manually (e.g., `Ctrl-c`), be sure to clean things up by running `~/benchmark/common/cleanup-bench.sh`.

Alternatively, if you want to pull the workers' logs for that failed run, `cd` to the **correct system directory** and use `~/benchmark/bench-finish.sh <log-prefix>`. The `cd` part is important (`bench-finish.sh` is fragile)! For example:
```bash
cd ~/benchmark/giraph/
../common/bench-finish.sh pagerank_orkut-adj.txt_16_20140101-123050
```

<br\>
Finally, any cancelled run's log files will not be cleaned up. To find these bad log files, use
```bash
~/benchmark/parser/log-checker.sh <log-dir>/*_time.txt
```  
or  
```bash
~/benchmark/parser/log-checker.sh <log-dir>/*_0_mem.txt
```

For example, `./log-checker.sh ~/benchmark/giraph/logs/*_time.txt`.

#### Giraph
If a run in Giraph is cancelled, also run `~/benchmark/giraph/kill-java-job.sh` to clean up lingering Java instances on the workers (and the master).

In general, failures can be diagnosed by checking the Hadoop web interface at `http://<public-ip>:50030`. Otherwise, look at the *worker* machines' Hadoop logs, located in their `~/hadoop-1.0.4/logs/userlogs/`.

In the console, Giraph outputs "INFO mapred.JobClient: map x% reduce 0%". Here are some signs of failure:
- x% never reaches 100% or 99%: usually because the input dataset doesn't exist on HDFS
- x% reaches 100% or 99% but starts *decreasing*: some machines have failed

#### GPS
If a run in GPS is cancelled, also run `~/benchmark/gps/stop-nodes.sh` to clean up GPS tasks. Make sure to `sleep 60` (on 4-32 machines) or `sleep 80` (on 64-128 machines) before performing another run.

GPS is notorious for hanging indefinitely on a failed job---the console will NOT show any warning signs. Be vigilant and monitor `http://<public-ip>:8888/workers.html` every now and then. One common failure is connections not being established with workers: this is indicated by "Latest Status Receive Time" and "Connection Establishment Time" being "null".

Lastly, `*_time.txt` log files are created only after a run for GPS, so search for `*_0_mem.txt` with `log-checker.sh` when cleaning up bad log files.

#### Mizan and GraphLab
Nothing needed! These systems clean up after themselves.

## Grabbing Results
todo