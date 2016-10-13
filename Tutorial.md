# Getting Started - Tutorial

## Definitions
* AWS - [Amazon Web Services](https://aws.amazon.com/) - a cloud computing services provider
* S3 - an AWS file storage service; Amazon S3 stores data (files) as objects within resources called "buckets"
* EMR - Elastic Map Reduce - an AWS cluster computing framework

-------------------------------------------------------------
## Overview

This tutorial guides the user through the steps necessary to perform an analysis.  It is assumed that any shell commands are executed using a _bash_ shell.

:red_circle: Note that this tutorial will require you to either create a new AWS S3 bucket, or use an existing bucket. As a result,
 these instructions will **require you to replace occurrences of the word _yourbucket_ (or _[YOUR BUCKET]_) with the name of the bucket you
 have created or chosen to use** - at various points in the instructions.

This tutorial is estimated to take up to an hour to complete.  There is a step in this tutorial that launches the
necessary computing resources on AWS.  This step takes approximately 20 minutes to complete. Once verified that this
step has started, the user can come back to the tutorial in 20 minutes to proceed with the remainder of the tutorial.

:red_circle: **It is estimated that the cost of this tutorial, charged to your AWS account, will be less than $5 USD**.  Make sure you
 follow the instructions to terminate the session once you have completed the tutorial.

## 1. Initial Setup
It is assumed the user has downloaded the _Falco_ framework and has extracted the files to a location of their
choice onto a Linux operating system environment.  This _location_ will be referred to as the _local resource_, and the
directory on the local resource that contains the _LICENSE_ file from the _Falco_ framework will be referred to as
the _home directory_.  Files related to this tutorial can be found in the _tutorial_ directory.

#### 1.1 Python 3 and required Python libraries

If your system does not have Python 3 installed, refer to [https://python.org](https://python.org)
for the relevant documentation.

The Python library _boto3_ is required to be installed.  _boto3_ provides a programming interface
 to AWS services.  To install boto3 for Python 3, issue the following command (Debian/Ubuntu):
```bash
sudo python3 -m pip install boto3
```
If this command fails due to _pip_ not being installed, the following commands work on Debian/Ubuntu related Linux systems:
```bash
# update system software
sudo apt-get update
# install pip for python 2
sudo apt-get install python-pip
# install pip for python 3
sudo apt-get install python3-pip
```

#### 1.2 Make sure you have access to an AWS account
If you are not part of an organisation that can provide you with IAM credentials, as described in Section 1.3 below, you will need to create an [AWS account](http://aws.amazon.com/).  Note that for this and subsequent AWS setup steps, this [Getting Started with AWS](http://docs.aws.amazon.com/gettingstarted/latest/wah/getting-started-prereq.html) documentation will be helpful.

#### 1.3 Obtain an AWS secret key
If you are not the AWS administrator, ask your AWS administrator for AWS _Access Key ID_ and _Secret Access Key_.

#### 1.4 Install the AWS Linux Client (AWS CLI)

The AWS CLI is a command line tool that interfaces to the AWS resources such as EC2 instances, EMR clusters, and S3
storage buckets.

```bash
sudo pip install awscli
```

#### 1.5 Configuring AWS Linux Client

Once installed, an initial configuration is required:

```bash
aws configure
```

When prompted, enter your _Access Key ID_ and _Secret Access Key_, and default AWS region.  Press `Enter` when prompted
for _output type_ if you are not sure about this element.

#### 1.6 Obtain an AWS EC2 key

Obtain the AWS EC2 key name that will be used to control access to the instances that comprise the EMR cluster.  A key
will have an extension _.pem_.  If you are familiar with AWS, you may already have an AWS EC2 key.  Otherwise, you may create a key with these [instructions](http://docs.aws.amazon.com/gettingstarted/latest/wah/getting-started-prereq.html#create-a-key-pair)

#### 1.7 Obtain access to or create an AWS S3 bucket

Create an [S3 bucket](http://docs.aws.amazon.com/cli/latest/reference/s3api/create-bucket.html) for use with _Falco_.

```bash
aws s3api create-bucket --bucket [YOUR BUCKET] --region us-west-2
```

Replace _[YOUR BUCKET]_ with your own bucket name.  Also replace _us-west-2_ if you would prefer to use a different region.  Once created, use the AWS CLI
[high level S3 commands](http://docs.aws.amazon.com/cli/latest/userguide/using-s3-commands.html) to work with your
bucket - e.g. copy files to or from your bucket, list the contents of your bucket, etc.

Additionally, AWS provides a [web interface](https://aws.amazon.com/console/) to S3 (and other services).

-------------------------------------------------------------

#### 1.8 Test access to the AWS management console
If you did not set up access to AWS yourself, you may have been provided a user name and password to access the AWS
management console.  You will also require your account ID.  The console can be accessed at the address (replace `[My_AWS_Account_ID]` with your account ID):

`https://[My_AWS_Account_ID].signin.aws.amazon.com/console/]`

The sign-on screen should look something like:

![AWS console sign-on page](http://bioinformatics.victorchang.edu.au/projects/falco/images/aws-console-signin.jpg)

The AWS management console has links to the various AWS services:

![AWS console sign-on page](http://bioinformatics.victorchang.edu.au/projects/falco/images/aws-console.PNG)

#### 1.9 Create Default AWS EMR Roles
The following link shows the necessary information on how to set up Roles for AWS EMR: [Create Default IAM Roles for Amazon EMR](http://docs.aws.amazon.com/cli/latest/reference/emr/create-default-roles.html)

:red_circle: **Note that this is a one-time only step for your organisation - check that it has not already been completed.**

```bash
aws emr create-default-roles
```

#### 1.10 AWS EMR Permissions
Make sure your user has the necessary permissions for both AWS EMR and AWS S3.  For the sake of completing this tutorial, if you are not in the AWS _Administrator_ group, you could configure or request that your user have the following IAM policies:
* AmazonS3FullAccess
* AmazonElasticMapReduceFullAccess

These policies can be configured from the AWS IAM Management console.

> :red_circle: At this stage, if time or user resources are limited (e.g. your local computing resource has less than 32G of RAM, or you do not have a fast internet connection), you may prefer to skip the preparatory steps and go straight to [Run the Tutorial](#runtutorial).  Otherwise, continue on to the next step.

## 2. Reference Genome

#### 2.1 Download the reference genome
In this tutorial, a human genome will be used.  The file is ~800M in size.

In a work directory of your choice, create a genome directory, and download the files:
```bash
mkdir genome_ref
cd genome_ref
wget http://hgdownload.cse.ucsc.edu/goldenPath/hg38/database/refFlat.txt.gz
wget ftp://ftp.sanger.ac.uk/pub/gencode/Gencode_human/release_21/GRCh38.genome.fa.gz
wget ftp://ftp.sanger.ac.uk/pub/gencode/Gencode_human/release_21/gencode.v21.chr_patch_hapl_scaff.annotation.gtf.gz
# unzip the files
gunzip *.gz
```

#### 2.2 copy the reference genome files to the AWS S3 bucket

Since _Falco_ does not require the genome _.fa_ file, you will only need to copy the two other reference
 files to the AWS S3 bucket.  At a _bash_ prompt from the `genome_ref` directory, execute the following command - __first change
 _[YOUR BUCKET]_ to your own bucket name__:

```bash
aws s3 sync . s3://[YOUR BUCKET]/falco-tutorial/genomes/hg38/genome_ref --exclude "*.fa" --exclude "*.fa.gz"
# change back to work directory
cd ..
```

-------------------------------------------------------------

## 3. Aligner Index

In this step, the index for both STAR and HISAT2 are created.

### 3.1 STAR Index

#### 3.1.1 Download and install STAR
Before proceeding with this step, ensure that your Linux system has the following dependencies installed: make, gcc, g++
glibc-static.

In the work directory:
```bash
wget -O STAR-2.5.2a.tar.gz https://github.com/alexdobin/STAR/archive/2.5.2a.tar.gz
tar -xzf STAR*.tar.gz
star_path=$( find . -name "STAR"|grep -E "/Linux_x86_64/" )
ln -s ${star_path%STAR} STAR
```

#### 3.1.2 Create the STAR index files

```bash
# create directory for star index
mkdir hg38_star_sparse_ref
STAR/STAR --runMode genomeGenerate --genomeDir hg38_star_sparse_ref/ --genomeFastaFiles genome_ref/GRCh38.genome.fa
 --genomeSAsparseD 2 --runThreadN 8 --sjdbGTFfile genome_ref/gencode.v21.chr_patch_hapl_scaff.annotation.gtf
```

You can adjust the number of threads used by modifying the number after _--runThreadN_.

The `hg38_sparse_ref/` directory should look something like:

File name |
--- |
chrLength.txt |
chrNameLength.txt |
chrName.txt |
chrStart.txt |
exonGeTrInfo.tab |
exonInfo.tab |
geneInfo.tab |
Genome |
genomeParameters.txt |
SA |
SAindex |
sjdbInfo.txt |
sjdbList.fromGTF.out.tab |
sjdbList.out.tab |
transcriptInfo.tab |

#### 3.1.3 copy the STAR index files to the AWS S3 bucket

```bash
aws s3 sync hg38_star_sparse_ref s3://[YOUR BUCKET]/falco-tutorial/genomes/hg38/star_index
```

replace `[YOUR BUCKET]` with the name of your bucket.

### 3.2 HISAT2 Index

:red_circle: **This step is not necessary for the tutorial as the tutorial uses STAR for aligner. However, if you plan on using HISAT2 during the tutorial, you will need to do the following step.**

#### 3.2.1 Download and install HISAT2

In the work directory:
```bash
wget -O hisat2-2.0.4.zip ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/downloads/hisat2-2.0.4-Linux_x86_64.zip
unzip hisat2*.zip
hisat_dir=$( find . -maxdepth 1 -type d -name "hisat2*")
ln -s $hisat_dir hisat
```

#### 3.2.2 Create HISAT2 index files

```bash
# create directory for hisat index
mkdir hg38_hisat_index
hisat/hisat2-build -p 8 genome_ref/GRCh38.genome.fa hg38_hisat_index/hisat2.index
```

You can adjust the number of threads used by modifying the number after _-p_.

The `hg38_hisat_index/` directory should look something like:

File name |
--- |
hisat2.index.1.ht2 | 
hisat2.index.2.ht2 | 
hisat2.index.3.ht2 | 
hisat2.index.4.ht2 | 
hisat2.index.5.ht2 | 
hisat2.index.6.ht2 | 
hisat2.index.7.ht2 | 
hisat2.index.8.ht2 |  

#### 3.2.3 copy the HISAT index files to the AWS S3 bucket

```bash
aws s3 sync hg38_hisat_index s3://[YOUR BUCKET]/falco-tutorial/genomes/hg38/hisat_index
```

replace `[YOUR BUCKET]` with the name of your bucket.

You may now wish to change directory to the _Falco_ home directory.
-------------------------------------------------------------

## 4. Read Data

#### 4.1 Obtain the Read Data
For this tutorial, a script - `get_data.sh` is provided in the _tutorial_ directory that will download a small number
of relatively small _FASTQ_ files (the total download size is approximately 380M, and a total of 10 individual files).
The files are from the freely accessible Sequence Read Archive ([SRA](http://www.ncbi.nlm.nih.gov/sra/)) database.  To
copy download and copy the files to a specified AWS S3 location, use the command (issued from your work directory):

```bash
tutorial/get_data.sh s3://[YOUR BUCKET]/falco-tutorial/data
```
Replace _[path-to-tutorial-directory]_ with the actual path to the tutorial directory and _[YOUR BUCKET]_ with the name of your bucket.

--------------------------------------------------------------

## 5. Supporting Software
_Falco_ is a framework that enables users to run software in a distributed cloud environment.  The analysis software components that are currently utilised by _Falco_ include _STAR_, _HISAT2_, _featureCount_, _HTSeq_ and _Picard Tools_.  This tutorial also makes use of pre-processing software such as _Trimmomatic_.  This software needs to be uploaded to your AWS S3 bucket - to enable Falco to install the software on the nodes of the EMR cluster.

#### 5.1 Obtain and upload supporting software to S3
There is a script located in the `source/cluster_creator` directory that downloads the required software to your local resource (in a temporary directory) and then uploads the files to your S3 bucket.  **From the _Falco_ home directory**:

```bash
source/cluster_creator/prepare_install_files.sh s3://[YOUR BUCKET]/falco-tutorial/software_install
```

--------------------------------------------------------------

## <a name="runtutorial"></a>6. Run the tutorial ##
In this section the following icons will be used to flag tasks that may need completing:

* :heavy_exclamation_mark: - this is a task that needs to be completed
* :interrobang: - this task may or may not be compulsory, and will depend on the circumstances as explained at the location of the icon

#### 6.1 Give values for S3 bucket and User Name
The tutorial files have a number of locations that have a placeholder called _username_ and _yourbucket_.  Change these
placeholders to your values.  In a _bash shell_, **from the _Falco_ home directory**, edit and submit the following command: :heavy_exclamation_mark:

```bash
# preplace the bracketed sections with your details
sed -i.bak 's/username/[YOUR USER NAME]/g ; s/yourbucket/[YOUR BUCKET NAME]/g' tutorial/*.config
# EXAMPLE ONLY: if your user name if "fred" and your AWS bucket is "falco-test", then you would use the following command
#sed -i.bak 's/username/fred/g ; s/yourbucket/falco-test/g' tutorial/*.config
```

:interrobang: Additionally, **if your AWS S3 region is not _us-west-2_**, issue the following command:
```bash
sed -i.bak.reg 's/us-west-2/[YOUR REGION]/g' tutorial/*.config
# change [YOUR REGION] to the name of your region
# EXAMPLE (if your region is us-west-1): sed -i.bak.reg 's/us-west-2/us-west-1/g' tutorial/*.config
```

The original `.config` files in the tutorial directory will now have the file extension `.config.bak` should you wish to
 restore the original files.

#### 6.2 Launch the AWS EMR cluster
:heavy_exclamation_mark: First open the file `tutorial/emr_cluster.config` and check that the `[EMR_nodes]` section is similar to the following:
```bash
[EMR_nodes]
key_name = yourkey
service_role = EMR_DefaultRole
instance_profile = EMR_EC2_DefaultRole
master_instance_type = r3.4xlarge
master_instance_count = 1
core_instance_type = r3.4xlarge
core_instance_count = 2
core_instance_spot = True
core_instance_bid_price = 1
```
The `[EMR_nodes]` section contains a line that starts with `key_name =`.  The computing resources created by the AWS EMR
framework uses public–key cryptography to encrypt and decrypt login information.  You need to supply your key name here.
 For example, if your encryption key file is `my-key-name.pem`, the corresponding line in the configuration file should
 read `key_name = my-key-name`.  :heavy_exclamation_mark: **Go ahead and edit this entry - enter your key name.**.

:red_circle: Also be aware of the [charges](https://aws.amazon.com/elasticmapreduce/pricing/) that you may incur from AWS for
the creation of this cluster.  The master instance will be an _on-demand_ type, whilst the two core instances are _spot_
instance types.  It is estimated the cost of the cluster for this tutorial, if terminated within 1 hour, will be less
than $5 USD.  This cost is based on the AWS region _us-west-2 - US West (Oregon)_.

When ready, **in the home directory of the _Falco_ code**, issue the following command to start the cluster: :heavy_exclamation_mark:

```bash
python3 launch_cluster.py --config tutorial/emr_cluster.config
```

When the command is processed, the user will receive a response, of the form:
```bash
Cluster has been launched with ID j-1FDPU9CHN79W9
```

Make a note of your _cluster ID_ for future reference.

#### 6.3 Monitor the EMR Cluster
:heavy_exclamation_mark: Monitor the status of the EMR cluster via the [AWS EMR console](https://console.aws.amazon.com/elasticmapreduce).  When
the status of your cluster is _Ready_, you may proceed with the _steps_ required for completing the analysis.

![AWS EMR cluster list](http://bioinformatics.victorchang.edu.au/projects/falco/images/aws-emr-cluster-list.jpg)

Click on your cluster to obtain more information about your cluster.

![AWS EMR cluster](http://bioinformatics.victorchang.edu.au/projects/falco/images/emr-cluster.jpg)

:red_circle: Since the nodes that are launched as part of this cluster use AWS _spot_ instance types, it is possible that the market price for the instances exceeds the bid price.  If this is the case, then the cluster will not start until the market price falls below the bid price.  You can monitor the market price for the spot instances via the [AWS EC2 Mangement Console](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#).  You can decide if you want to terminate your EMR cluster and either try again later, or modify the bid price in the file `tutorial/emr_cluster.config`.

#### 6.4 Upload the Manifest file
Falco requires a _manifest_ file to list the FASTQ filenames representing the data input.  The required format is a tab delimited text file.  This file has been provided for this tutorial and is located at `tutorial/data.manifest`.  Upload the manifest file to your AWS S3 bucket: :heavy_exclamation_mark:

```bash
# issue this command from the Falco home directory
aws s3 cp tutorial/data.manifest s3://[YOUR BUCKET]/falco-tutorial/data.manifest
# replace [YOUR BUCKET] with the name of your bucket
```

> :red_circle: The following three instructions that launch jobs can be issued one after the other - without waiting for the previous job to finish.  The EMR framework will launch jobs in order, and only after the previous job has completed. 

#### 6.5 Launch the Split job
The split job takes the original data and splits it into smaller sized files for more efficient processing by
_Falco_.  The original input data stored on AWS S3 will not be removed.  The modified data will be stored in a new
 AWS S3 location as specified in the configuration file `tutorial/split_job.config`. Type the following command at a command prompt in the _Falco_ home directory: :heavy_exclamation_mark:

```bash
python3 submit_split_job.py --config tutorial/split_job.config
```

#### 6.6 Launch the Pre-processing job
In _Falco_, the pre-processing step is optional.  However, for this tutorial, an example pre-processing script is
provided, and this step is compulsory to complete the tutorial as configured.

First examine the configuration file `tutorial/preprocessing_job.config`.  The config file specifies which _bash_
scripts are used for the pre-processing.  You may wish to also examine these scripts to see how the pre-processing works
in this case.  Type the following at a command prompt from the _Falco_ home directory: :heavy_exclamation_mark: 

```bash
python3 submit_preprocessing_job.py --config tutorial/preprocessing_job.config
```

#### 6.7 Launch the Analysis job
This is the main analysis job that processes the pre-processed data to determine the counts of features.  The output
be two _.csv_ files: the actual counts of features, and a separate file detailing quality assurance statistics relating
to these counts.

The configuration file `tutorial/analysis_job.config` contains the settings for the analysis job with _STAR_ as the aligner
and _featureCount_ for quantification - including any extra parameters for the tools used.  The configuration file
also specifies the AWS S3 location for the final output _.csv_ files.  Enter the following at a command prompt from the _Falco_ home directory: :heavy_exclamation_mark:

```bash
python3 submit_analysis_job.py --config tutorial/analysis_job.config
```
> :red_circle: To change the alignment and/or quantification tool used in the analysis job, simply modify the `aligner_tool` and `counter_tool` option in the analysis configuration file (`analysis_job.config`).


#### 6.8 Monitor Steps
Note that, as long as the above three steps (split, preprocess, and analysis) are entered in that order, the steps may
 be entered one after the other - without having to wait until the previous step finishes.  The EMR framework ensures
 that a step does not start until the previously queued step has completed.

:heavy_exclamation_mark: Monitor the status of each step using the [AWS EMR console](https://console.aws.amazon.com/elasticmapreduce) - in the
_Step_ section.

![AWS EMR steps](http://bioinformatics.victorchang.edu.au/projects/falco/images/emr-steps.jpg)

#### 6.9 Monitor S3 files
Use the [AWS S3 Console](https://console.aws.amazon.com/s3) to monitor files in your S3 bucket.

#### 6.10 Download results and Terminate Cluster
To download a file from AWS S3 to your current directory, edit the following command with your details and execute at a
_shell_ command line: :heavy_exclamation_mark:
```bash
aws s3 cp s3://[YOUR BUCKET]/falco-tutorial/[YOUR USER NAME]/analysis/samples_expression.csv .
# you can also list all the AWS S3 files that begin with a particular prefix:
#aws s3 ls s3://[YOUR BUCKET]/falco-tutorial/[YOUR USER NAME]/analysis/
```
Alternatively, you could see a listing of the results via the [AWS S3 Console](https://console.aws.amazon.com/s3) by
navigating to your bucket and output location.

![AWS S3](http://bioinformatics.victorchang.edu.au/projects/falco/images/aws-s3.jpg)

:red_circle: **As AWS charges by the hour for usage of its services, the user should terminate their cluster when finished.  This is
done by selecting your cluster on the AWS EMR console _Cluster List_, and clicking the _Terminate_ button.**



[[Home|Home]]