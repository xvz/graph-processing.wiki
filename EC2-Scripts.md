### Contents
- [Tagging Conventions](#tagging-conventions)
  * [Searching for Instances](#searching-for-instances)
  * [Manual Tagging](#manual-tagging)
- [Manual Setup](#manual-setup)
  * [Creating a Key Pair](#creating-a-key-pair-create-kp)
  * [Creating a Security Group](#creating-a-security-group-create-sg)
  * [Creating a Cluster](#creating-a-cluster-launch)

The primary (and only) EC2 script is `*/ec2/uw-ec2.py`. Here we describe it in some detail.


## Tagging Conventions
Upon `launch`, the script assigns the tags `cluster` and `master` to spot requests, instances, and EBS volumes. `cluster` is the cluster's name, while `master` is a boolean (`True` or `False`) indicating whether or not the resource is the master's.

For *n* slave machines, if *n* is 4, 8, 16, 32, 64, or 128, the cluster names are cloud, cld, cw, cx, cy, cz respectively. For all other values, the cluster name is `c<n>x`. For example, c10x for 10 slaves.

When `init` is used, the script assigns a `name` tag to the instances and EBS volumes. The master has `<cluster-name>0`, while slaves have `<cluster-name>i` for *i* ranging from 1 to *n*. For example, the cluster cw is tagged with cw0 for the master, and cw1, cw2, ..., cw16 for the slaves.

### Searching for Instances
To find instances in the [EC2 console](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:), enable the `cluster`, `master`, and `name` tags:

[!["Show Tags"](images/instances.png)](images/instances.png)

Alternatively, directly filter for them using "Search Instances".

### Manual Tagging
If you ever need to tag an instance manually to follow the conventions, do so via [Instances](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:):

[!["Assign Tags"](images/tags.png)](images/tags.png)


## Manual Setup
Here we detail how to manually obtain the results that are automated by the script. As well, options for `uw-ec2.py` are highlighted in [...]s.

### Creating a Key Pair (`create-kp`)
1. Go to the EC2 console and ensure that you are in [us-west-2](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2).

2. Select [Key Pairs](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#KeyPairs:) in the sidebar.

3. Create and save the `.pem` key to your local machine.

  Note: We recommend using `uwbench` as the key name and saving it to `*/ec2/uwbench.pem`. These are the defaults assumed by `uw-ec2.py`.

### Creating a Security Group (`create-sg`)
1. Go to the EC2 console and select [Security Groups](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SecurityGroups:).

2. Click on "Create Security Group" and choose inbound settings as pictured:

  [!["Security Group"](images/sg.png)](images/sg.png)

  Note: Like with the key pair, `uwbench` is the default name assumed by `uw-ec2.py`.

### Creating a Cluster (`launch`)
We'll go over how to launch spot instances: on-demand differs by one check box (see [step 3](#step3)).

First, select [Spot Requests](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:) from the sidebar and click "Request Spot Instances".

#### Master
1. Select an AMI by searching for "uw-master" or its AMI image ID (see `AMI_MASTER` in [uw-ec2.py](../blob/master/ec2/uw-ec2.py)).

  [!["Select AMI"](images/master1.png)](images/master1.png)

  [`--ami-master` specifies the master's AMI image.]

2. Select "All generations" and choose m1.xlarge as the instance type.

  [!["Select Instance Type"](images/master2.png)](images/master2.png)

  [`-t` or `--instance-type` specifies the instance type.]

3. Now fill in some relevant options:<a name="step3"></a>

  [!["Configure Details"](images/master3.png)](images/master3.png)  
  - 1\. "Number of instances" is just 1 for the master.  
  - 2\. Check "Request Spot Instances" to get spot instances.  
    * 2a\. For spot instances, specify a maximum price ($ per hour per instance).  
    * 2b\. Also specify the launch group---this should be the cluster's name!  
  - 3\. Select us-west-2c for the availability zone.

  [`-p` or `--spot-price` specifies the spot price, `-z` or `--zone` specifies the availability zone.]

4. Specify (1) the size of the master's volume (see [Resizing Cluster Volumes](setting-up-ec2#resizing-cluster-volumes)) and (2) whether you want the master's volume to be deleted automatically upon termination (also see [Terminating EC2](terminating-ec2)).

  [!["Volume Details"](images/master4.png)](images/master4.png)

  [`--master-size` sets the master volume's size, `--persist-master-vol` is equivalent to unticking the check box.]

  **Note**: For spot instances, you may want to uncheck the box so that you don't lose your log files/results when your master gets terminated due to price spikes.

5. Assign the appropriate tags, following [Tagging Conventions](#tagging-conventions), so that `uw-ec2.py` works correctly when/if you ever need it.

  [!["Assign Tags"](images/master5.png)](images/master5.png)

  **Note**: If this is a spot request, this will NOT tag the instance that is created! So you must do that manually too. Furthermore, this does not tag the associated EBS volume.

6. Assign the appropriate security group.

  [!["Assign SG"](images/master6.png)](images/master6.png)

  [`-g` or `--security-group` specifies the security group name.]

7. Double check the configuration details and launch. Be sure to select the correct key pair!

  [!["Review and Launch"](images/master7.png)](images/master7.png)

  [`-k` or `--key-pair` specifies the key-pair to associate instances with.]

Now monitor the [EC2 Dashboard](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2), [Instances](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:), or filter for "Open" requests in [Spot Requests](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:). to wait for the spot requests to be granted and the instances to start.

#### Slaves
Starting the slave instances is similar to starting the master.

1. Select an AMI by searching for "uw-slave" or its AMI image ID (see `AMI_SLAVE` in [uw-ec2.py](../blob/master/ec2/uw-ec2.py)).

  [!["Select AMI"](images/slave1.png)](images/slave1.png)

  [`--ami-slave` specifies the slave's AMI image.]

2. Same as the master.

3. The options for the slaves differ slightly:

  [!["Configure Details"](images/slave3.png)](images/slave3.png)  
  - 1\. "Number of instances" is the number of slaves to launch.  
  - 2\. Same as the master. Ensure that the launch group matches the master's!
  - 3\. Same as the master. Ensure the availability zone matches the master's!

  [`-n` or `--num-slaves` specifies the number of slave machines.]

4. Same as the master. Note that `uw-ec2.py` has no option to disable "Delete on Termination" for slaves' EBS volumes.

  [`--slave-size` sets the slave volume's size.]

5. Like the master, assign the appropriate tags following [Tagging Conventions](#tagging-conventions).

  [!["Assign Tags"](images/slave5.png)](images/slave5.png)

  **Note**: Unlike the master, there is no easy way to tag each instance's `name` separately. However, `cluster` and `master` is all that's needed for `uw-ec2.py` to work correctly. Again, this does not tag EBS volumes (nor instances if the tags are for spot requests.)

6. Same as the master.

7. Same as the master.