# _Falco_ Installation

## Pre-requisites

### Operating system
_Falco_ is designed to be installed and run from a Linux environment.

### Python
_Falco_ requires the user's resource to have Python 3 installed.  If your resource does not have Python 3
installed, instructions to install python can be found at [https://python.org](https://python.org).

#### boto3
In addition to python 3 being installed, the user resource requires the python package _boto3_ to be installed.
_boto3_ is the AWS Software Development Kit for Python - which is what _Falco_ uses to interface with the AWS
resources.  More information about _boto3_ can be found at
[https://github.com/boto/boto3](https://github.com/boto/boto3)

To install boto3 on python 3 in a Linux environment, use the following command:

`sudo python3 -m pip install boto3`

If this command fails due to _pip_ not being installed, the following commands work on Debian related Linux systems:
```bash
# update system software
sudo apt-get update
# install pip for python 2
sudo apt-get install python-pip
# install pip for python 3
sudo apt-get install python3-pip
```

### AWS
#### AWS Command Line Interface
The AWS Command Line Interface (AWS CLI)client is a utility from which the user can interface with the AWS "universe":
list objects in an S3 database, check on a running EMR cluster, and many other functions.

Instructions on how to install the AWS CLI can be found at:
http://docs.aws.amazon.com/cli/latest/userguide/installing.html

In a Linux environment, the command to install the AWS CLI is:
`sudo pip install awscli`

Once installed, the AWS CLI needs to be configured with your AWS credentials.

#### AWS Credentials
_Falco_ requires the user to have an AWS account, and to additionally have created an _AWS Access Key_.  The _AWS
Access Key_ enables programmatic access to AWS resources.  For information on how to create an AWS Access key,
refer to:

[Managing Access Keys for IAM Users](http://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html)

When you have your AWS _Access Key ID_ and _Secret Access Key_, you should configure your AWS CLI, by typing the
following command:

`aws configure`

Enter the information as prompted, including the _Default region name_.  You may leave the _Default output format_ by
pressing `Enter` if you are unsure about this field.

Once this configuration is complete, you can use the AWS CLI by typing something like:

`aws help`

[[Home|Home]]