## Setting up EC2
See [Setting up EC2](Setting-up-EC2).

## Running Benchmarks
### Initialization
1. Connect to the master using `*/ec2/ssh-master.sh`.

2. Run `~/benchmark/common/ssh-check.sh` to ensure all the worker machines are connectable.

   Note: Sometimes one or two machines will crap out. Either wait a while or terminate them and replace them with new spot instances (see [Setting up EC2](Setting-up-EC2)). Given the worker machine's name (e.g., cw10), look up its private IP in the master's `/etc/hosts`. Use this to filter for the instance in the [EC2 console](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:). When the replacement instances are up and running, run `*/ec2/gen-hosts.sh` on your local machine or add their private IPs manually to `/etc/hosts` on the master.

2. On the master, execute `~/benchmark/init-all.sh`. (Ignore the "unable to resolve host" messages.)

   Note: If something goes wrong, just run `init-all.sh` again: it cleans things up before each run.

3. Next, execute `~/benchmark/datasets/load-files.sh` to load the datasets to HDFS.

   **Note 1**: We *strongly* recommend running this in a "screen" so that it continues even if the ssh connection is killed. Start a screen using `screen -R` and detach from it using `Ctrl+a d`. If your screen is attached to another ssh session, detach it using `screen -d`.

   **Note 2**: EBS volumes suffer from a first read/write penalty, so it may be worthwhile to dump the larger datasets before loading them to HDFS: e.g., `cat ~/datasets/uk0705-adj.txt > /dev/null`. If `sudo iotop` reports reads of >50MB/s, then there's no need to do this.

4. Finally, run `~/benchmark/bench-all.sh` to run all the experiments. Definitely run this in a screen!




## Shutting down EC2
See [Shutting down EC2](Shutting-down-EC2).