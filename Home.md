# My first experiences with Amazon Cloud
commands, codes, useful links, etc.

***

>After attending an AWS workshop at the end of Mar 2016, I wrote down everything in detail for my colleagues, while I tried and played with AWS. I am re-writing them here, in a hope that someone outside the lab will benefit from them as well. 
>
>I am currently a senior bioinformatics scientist at Harvard Medical School, working on building automated genomic data analysis pipelines on Amazon Cloud for the 4D Nucleome Data Coordination and Integration Center.

## AWS
[[Test1]] : Launching a linux EC2 (VM) instance, sshing into it from orchestra, copying files from orchestra using sftp and running EMSAR.  
[[Test2]] : Creating an S3 bucket (storage), creating an admin user, launching a linux EC2 instance from the admin user, and copying files from S3 to EC2.  
[[Test3]] : Mounting an S3 bucket to an EC2 instance and running EMSAR on the input files in the mounted S3 directory.  
[[Test4]] : Creating an AMI (Amazon Machine Instance) and using it to spin up a new EC2 instance.  
[[Test5]] : Creating a very simple autoscaling group using a Console and running EMSAR-BUILD on it.  
[[Test6]] : Creating and managing an autoscaling group using a command line interface.  
[[Test7]] : Passing on a shell script to an EC2 instance to run.  
[[Test8]] : Using an IAM role to grant S3 access to EC2 instances without sharing user credentials.  
[[Test9]] : Using a Java code to create an S3 bucket and upload a file.  
[[Test10]] : Creating an SQS (queue), sending, receiving and parsing messages, creating an autoscaling group that can take a message from the queue and run EMSAR with different output  
cost allocation report by tagging resources: http://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/configurecostallocreport.html  
[[Test11]] : Creating a container instance in a ECS (EC2 Container Service) cluster, registering an emsar docker image as a task and run the docker on a container instance.   
[[Test12]] : Launching a self-terminating EC2 instance using command-line, that copies data from S3, runs a CWL workflow and puts output back to S3.  
[[Test13]] : Creating a simple pipeline-running framework directly on aws, which includes parsing a JSON file that describes a task, downloading data, cwl and other necessary scripts from S3, running the CWL pipeline, creating a postrun JSON that includes the status and passing it to S3, and then self-terminating.  
[[Test14]] : Creating an EFS (Elastic File System) and mounting it to two EC2 instances simultaneously.  
[[Test15]] : Combining docker with EFS  