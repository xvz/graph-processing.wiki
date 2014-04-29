1. Run `*/ec2/terminate-workers.sh` on your local machine. This **terminates** all worker machines for a particular cluster.

2. Go to [Instances](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:) on the EC2 dashboard and terminate the master machine manually.

3. If the master's storage/EBS volume was not set to "Delete on Termination", go to [Volumes](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Volumes:) and delete its volume manually if it is no longer of use. (If `assign-tags.sh` was used, the volume will be tagged with the master's name.)