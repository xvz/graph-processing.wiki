Our experiments were performed on us-west-2c, which is [US West (Oregon)](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#) in the EC2 console.

### Contents
* [Initial AWS Setup](#initial-aws-setup)
* [Automated Setup](#automated-setup)
* [Manual Setup](#manual-setup)

## Initial AWS Setup
The following are one-time setups that need to be done prior to starting clusters.

#### AWS CLI and boto
The scripts in `*/ec2/` make use of [AWS CLI](https://aws.amazon.com/cli/), a command line interface that interacts with AWS services, and also the [boto](https://github.com/boto/boto) Python package.

To install AWS CLI and boto, ensure Python and pip are both installed (for Ubuntu, use the repo; for Cygwin, use [get-pip.py](http://www.pip-installer.org/en/latest/installing.html)) and run `sudo pip install awscli boto`.

Next, you'll need to setup the appropriate AWS credentials:

1. Login to the AWS console and go the [AWS IAM system](https://console.aws.amazon.com/iam).

2. Select [Users](https://console.aws.amazon.com/iam/home?#users) and click on "Create New User". Enter a user name (e.g., "awscli").

3. Obtain the `Access Key ID` and `Secret Access Key`.

4. On your local machine, create `~/.aws/config` containing:
  ```
  [profile default]
  aws_access_key_id=<Access Key ID>
  aws_secret_access_key=<Secret Access Key>
  region=us-west-2
  ```
  For the previous example, this would be:
  ```
  [profile default]
  aws_access_key_id=AKIAIU7U34HNHZJJYNXQ
  aws_secret_access_key=iZQuZ7zeeePww5r+WdAEdhboUE+svBtkuoPtHPHX
  region=us-west-2
  ```

5. Similarly, create `~/.boto` containing:
  ```
  [Credentials]
  aws_access_key_id = <Access Key ID>
  aws_secret_access_key = <Secret Access Key>
  ```

That's it!

## Automated Setup
#### First Time Setup
If this is the first time EC2 was setup, you'll need to create a key pair and security group.

1. Create a key pair using `*/ec2/uw_ec2.py create-kp`. This will be named `uwbench` and saved as `*/ec2/uwbench.pem`.

2. Create a security group using `*/ec2/uw_ec2.py create-sg`. The security group will be named `uwbench`.

Note: The key pair name and security group name can be changed with the `--key-pair` and `--security-group` flags respectively. If you use these flags, make sure to specify them elsewhere too.

#### Creating a cluster
1. Run `*/ec2/uw_ec2.py launch -n <slaves> -p <spot-price>`. This will create a cluster of m1.xlarge machines, with 1 master and `<slaves>` slaves, all [spot instances](https://aws.amazon.com/ec2/purchasing-options/spot-instances/) with a maximum price of `<spot-price>`. 

  Note 1: `<spot-price>` is the maximum $ per hour per instance you are willing to pay. We recommend 0.10 to 0.20, but adjust according to your budget.

  Note 2: To run a cluster of [on-demand instances](https://aws.amazon.com/ec2/pricing/) (and [here](https://aws.amazon.com/ec2/previous-generation/)), use `*/ec2/uw_ec2.py launch -n <slaves>`.

2. Run `*/ec2/uw_ec2.py init -n <slaves>` to initialize the cluster. `<slaves>` is the same as before.

Note 1: 

Note 2: If you do not want the master's EBS volume to be deleted on termination, add the `--persist-master-vol` flag.

## Manual Setup
**Note**: Both key pair and security groups can be automatically created! Use `*/ec2/uw_ec2.py create-kp` and `*/ec2/uw_ec2.py create-sg` respectively.

#### Key Pair
A key is needed to connect to the EC2 instances and for setting things up.

1. If you do not have a key, go to the EC2 console and ensure that you are in [us-west-2](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2). Select [Key Pairs](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#KeyPairs:) in the sidebar and save the `.pem` key to your local machine.

  Note: We recommend using `uwbench` as the key name and saving it to `*/ec2/uwbench.pem`. These are the defaults assumed by the various scripts.

2. Modify `*/ec2/get-pem.sh` to point to your `.pem` key if it is not saved as `*/ec2/uwbench.pem`.

#### Security Group
Go to the EC2 console and select [Security Groups](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SecurityGroups:). Click on "Create Security Group" and choose incoming settings as pictured:


#### Creating a cluster
1. Select [Spot Requests](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:) from the sidebar and click "Request Spot Instances".

2. Follow the illustrated steps below:

3. Wait until the spot instances have all started up. (Either monitor the dashboard, [Instances](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:), or filter for "Open" requests in [Spot Requests](https://console.aws.amazon.com/ec2/v2/home?region=us-west-2#SpotInstances:).)

4. Once all requests are "Active", run `*/ec2/assign-tags.sh` on your local machine. This tags the instances using the tag names of the spot requests.

5. Run `*/ec2/gen-hosts.sh`. This creates and uploads the `/etc/hosts` file to the master machine and also updates its hostname.

6. Connect to the master using `*/ec2/ssh-master.sh`.