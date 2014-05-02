1. Run `*/ec2/uw-ec2.py -n <slaves> terminate` on your local machine. This **terminates** (deletes) all instances and their EBS storage. (See also: [Starting, Stopping, Terminating](setting-up-ec2#starting-stopping-terminating))

2. If the master's EBS volume is not automatically deleted (e.g., due to `--persist-master-vol`), go to [Volumes](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Volumes:) and delete it manually. The volume is tagged with the master's name and should be "available". For example:
[!["Available volume"](images/vols.png)](images/vols.png)