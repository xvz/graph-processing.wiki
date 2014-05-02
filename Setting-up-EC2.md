Our experiments were performed on us-west-2c, which is [US West (Oregon)](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#) in the EC2 console.

### Contents
* [Setting up boto](#setting-up-boto)
* [Automated Setup](#automated-setup)
* [Manual Setup](#manual-setup)

## Setting up boto
The `*/ec2/uw-ec2.py` script make use of the [boto](https://github.com/boto/boto) Python package.

To install boto, ensure Python and pip are both installed (for Ubuntu, use the repo; for Cygwin, use [get-pip.py](http://www.pip-installer.org/en/latest/installing.html)) and run `sudo pip install boto`.

Next, you'll need to set up the appropriate AWS credentials:

1. Login to the AWS console and go the [AWS IAM system](https://console.aws.amazon.com/iam).

2. Select [Users](https://console.aws.amazon.com/iam/home?#users) and click on "Create New User". Enter a user name (e.g., "awscli"):

  [!["Create User"](images/cred1.png)](images/cred1.png)

3. Copy down the `Access Key ID` and `Secret Access Key`.

  [!["Security Credentials"](images/cred2.png)](images/cred2.png)

4. Assign "Power User Access" permissions to the user:

  [!["Power User Access"](images/cred3.png)](images/cred3.png)

5. On your local machine, create `~/.boto` containing:
  ```
  [Credentials]
  aws_access_key_id=<Access Key ID>
  aws_secret_access_key=<Secret Access Key>
  ```
  For the previous example, this would be:
  ```
  [Credentials]
  aws_access_key_id=AKIAJCXHDFHKDMGRDSWQ
  aws_secret_access_key=7zOngn72gn/vfDxoqJoX2wUYiYH/VWwiGwdX4Ng4
  ```

That's it!

## Automated Setup
### First Time Setup
If this is your first time setting up EC2, you'll need to create a key pair and security group:
```
*/ec2/uw-ec2.py create-kp
*/ec2/uw-ec2.py create-sg
```

`create-kp` creates a key pair named `uwbench` and saves the private key as `*/ec2/uwbench.pem`. You'll need this for SSHing to the instances.

`create-sg` creates a security group named `uw-bench`, containing the necessary connection rules.

Note: The key pair and security group names can be customized with `--key-pair` and `--security-group` respectively. If you use this, be sure to specify the flags elsewhere too.

### Creating a cluster
Launch, initialize and connect to a cluster by using:
```
*/ec2/uw-ec2.py launch
*/ec2/uw-ec2.py init
*/ec2/uw-ec2.py connect
```
This creates a cluster of m1.xlarge instances (1 master and 4 slaves), performs some initialization tasks, and then SSHs to the master.

We recommend trying things out with t1.micro instances (free, except for storage costs):
```
*/ec2/uw-ec2.py -n <num_slaves> -t t1.micro launch
*/ec2/uw-ec2.py -n <num_slaves> init
*/ec2/uw-ec2.py -n <num_slaves> connect
```
where `<num_slaves>` is the number of slave machines (>0).

**Note**: While `<num_slaves>` can be anything >0, it must be 4, 8, 16, 32, 64, or 128 for the batch benchmarking scripts to work correctly (see [Benchmarking Scripts](benchmarking-scripts)).

To launch [spot instances](https://aws.amazon.com/ec2/purchasing-options/spot-instances/), add the flag `-p <spot-price>`. `<spot-price>` is the maximum $ per hour per instance you are willing to pay. If the market price exceeds this, your instances are terminated. We recommend 0.20 for m1.xlarge on us-west-2c. You can check the market price by going to [Spot Requests]((https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:)) and clicking on "Pricing History".

Without the `-p` flag, the instances are [on-demand instances](https://aws.amazon.com/ec2/pricing/) (and [here](https://aws.amazon.com/ec2/previous-generation/)), which are more expensive but will not be terminated due to market price.

### Starting, Stopping, Terminating
For an existing on-demand cluster, you can stop and start its instances by using:
```
*/ec2/uw-ec2.py -n <num_slaves> start
*/ec2/-uw-ec2.py -n <num_slaves> stop
```
A stopped cluster can be started again (its "temporary" ephemeral storage is deleted, but its EBS storage volumes stay intact).

To terminate (kill) a cluster, use:
```
*/ec2/uw-ec2.py -n <num_slaves> terminate
```
This deletes all instances and their EBS storage volumes! (See also: [Terminating EC2](terminating-ec2))


## Manual Setup
**Note**: Both key pair and security groups can be automatically created! See [First Time Setup](#first-time-setup).

### Key Pair
1. Go to the EC2 console and ensure that you are in [us-west-2](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2).

2. Select [Key Pairs](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#KeyPairs:) in the sidebar.

3. Create and save the `.pem` key to your local machine.

  Note: We recommend using `uwbench` as the key name and saving it to `*/ec2/uwbench.pem`. These are the defaults assumed by `uw-ec2.py`.

### Security Group
1. Go to the EC2 console and select [Security Groups](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SecurityGroups:).

2. Click on "Create Security Group" and choose incoming settings as pictured:


### Creating a cluster
1. Select [Spot Requests](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:) from the sidebar and click "Request Spot Instances".

2. Follow the illustrated steps below:

  **Note**: Tag names are critical for `uw-ec2.py` to work correctly! The cluster names for 4, 8, 16, 32, 64, and 128 slaves are cloud, cld, cw, cx, cy, cz. These are special because they are what we experimented with. All other numbers of slaves have the name `c<slave>x` (e.g., c10x for 10 slaves). The master's name must be cluster-name0 (e.g., cw0) while all slaves' names are cluster-name (e.g., cw).

3. Wait until the spot instances have all started up. (Either monitor the dashboard, [Instances](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:), or filter for "Open" requests in [Spot Requests](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:).)

4. Once all requests are "Active", tag the spot instances using ???. This tags the instances using the tag names of the spot requests.

5. Run `*/ec2/uw-ec2.py -n <num_slaves> init`, where `<num_slaves>` is the number of slave machines in the cluster.