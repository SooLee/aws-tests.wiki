# Summary
First, you have to get an account at AWS (Amazon Web Services). Then, you can launch virtual servers (called EC2 instances) with your own configuration (e.g. OS and spec), with a public IP. These servers will be running until you terminate them. Once you have a virtual server, you can ssh to it using this public IP, and your identification key file that was generated while launching the instance. You can also copy files using sftp and run programs on the EC2 VM server. There is a free tier option for light computing and storage, which is good for testing (but not optimal for WGS analysis for example).
 
I Signed up for Amazon AWS at https://aws.amazon.com.
I chose the Basic option with 750hr/month + 5GB storage free tier for 1 yr. Anything that goes beyond this free tier range will be charged on your credit card. (I had to typed in my credit card information as I signed up.)

Tutorial on how to launch a Linux EC2 VM instance on Amazon.
<https://aws.amazon.com/getting-started/tutorials/launch-a-virtual-machine/>

***

# Step-by-step:
## Launching an EC2 instance

From my local Windows desktop machine (OS shouldn't matter), I opened a browser, go to https://aws.amazon.com, signed into the Console. Under 'AWS Services', I chose EC2.  

I first clicked **'Launch Instance'** (big blue button)  
Then, I configured my instance as follows:
  
1. I created an _Amazon Linux_ instance (OS)  
2. then chose the _t2.micro_ type (spec) : 1 CPU, 1GB memory, low-to-moderate network performance, 8GB storage  
3. Clicked 'Launch'  
4. selected **'create key pair'** from a dropdown menu. Named it 'aws1'. and Downloaded it. (The file name is 'aws1.pem')  
5. Launched using the key pair I just created.  
6. Clicked **'Launch'** (now it really launches an instance)  
7. I got the following message on the browser:

  ```
  "Your instances are now launching
  The following instance launches have been initiated: i-098dcf9f0ce4f9d33 "
  ```

8. When I clicked 'View Instance' I could see the public IP for the instance. (in my case it was 52.91.228.7)  
Creating billing alerts  
9. I also created a billing alert by clicking 'Create billing alerts' and checking 'Receive billing alerts' and clicking 'save preferences'. (optional, just to prevent my usage from going beyond the limit)  


## Connecting to an EC2 instance
Can I connect to the Amazon EC2 instance that I just launched from terminal?  

You need a key pair file and the IP address of your EC2 instance. (The IP address was obtained by 'View Instance' as above.)  

1. I copied the key pair .pem file to orchestra (Linux sever at Harvard). ~sl325/.ssh/aws1.pem.  
2. Then, connected to orchestra using putty, and typed the following:  

  ```
  ssh -i .ssh/aws1.pem ec2-user@52.91.228.7
  ``` 

  Then, I got the following message:  
  
  ```
  The authenticity of host '52.91.228.7 (52.91.228.7)' can't be established.
  RSA key fingerprint is af:53:b9:89:19:60:a3:19:db:4f:17:24:ec:1d:bb:a7.
  Are you sure you want to continue connecting (yes/no)? yes
  Warning: Permanently added '52.91.228.7' (RSA) to the list of known hosts.
  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
  @ WARNING: UNPROTECTED PRIVATE KEY FILE! @
  @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
  Permissions 0644 for '.ssh/aws1.pem' are too open.
  It is required that your private key files are NOT accessible by others.
  This private key will be ignored.
  bad permissions: ignore key: .ssh/aws1.pem
  Permission denied (publickey).
  ```

  According to the tutorial for Windows (default), "You should then see the welcome screen for your instance and you are now connected to your AWS Linux virtual machine in the cloud." but that's not what's happening.

  I tried changing the file permission so others couldn't see it. (This part is missing in the 'Windows' tab of the tutorial, but it was in the 'Mac/Linux' tab.)  

  `chmod go-r .ssh/aws1.pem`  
  or `chmod 400 .ssh/aws1.pem`  

  Now it works!  

## Copying files to an EC2 instance

1. Can I copy files using scp?  
  I tried the following:  

  ```
  scp -r emsar_test_aws/ -i .ssh/aws1.pem ec2-user@52.91.228.7:~
  ```  

  It didn't work.  
 
2. Can I copy files using sftp?  
  Then, I tried the following.  

  ```
  sftp -oIdentityFile=.ssh/aws1.pem ec2-user@52.91.228.7:
  mput emsar_test_aws/*
  exit
  ```

  Yes!  
  Now I want to see if those files are on the EC2 instance. 
 
  ```
  ssh -i .ssh/aws1.pem ec2-user@52.91.228.7
  [ec2-user@ip-172-31-54-214 ~]$ ls
  emsar master.zip Vicugna.L101.100K.f290-300.PE.mm2.BAM Vicugnia.L101x2.rsh
  ```

  Yes!  

## Running a program on an EC2 instance

Can I run something on EC2 instances?  
For a test, I ran emsar on an alpaca transcriptome.  

```
[ec2-user@ip-172-31-54-214 ~]$ unzip master.zip
[ec2-user@ip-172-31-54-214 ~]$ emsar-master/src/emsar -P -B -I Vicugnia.L101x2.rsh out out Vicugna.L101.100K.f290-300.PE.mm2.BAM

input fastafile name=
input rshfile name= Vicugnia.L101x2.rsh
Input type= BAM
Paired-end= y
strand type= ns
Multisample= n
Max_Fraglen= 400
Min_Fraglen= 1
MAX_REPEAT= 100
bias model= 0 (no bias model)
positional bias training length= 1000
positional bias impute training length= 200
fasta header option= E
MAX_Thread= 1
NUM_ROUND= 4
CONVERGENCE_EPSILON= 1e-09
CONVERGENCE_EPSILON_STEPSIZE= 1e-15
MAX_NITER_MLE= 200000
MAX_NLOOP_MLE= 100
binsize = 5000
taglen = 2
print segments = n
print suffix aray = n
print rsh structure = n
finished reading options and arguments..
reading rsh array... :03/30,21:39:06
done reading rsh. rshsize=635
reading alignment file(s)... :03/30,21:39:11
alnfile[0]=Vicugna.L101.100K.f290-300.PE.mm2.BAM
reading bam..
scanning rsh array and constructing EUMA, ReadCount and CT array... :03/30,21:39:13
max_tid=12703, rshsize=635, rshsize_single=0, max_cid=13338
constructing transcript-combination array... :03/30,21:39:13
constructing disjoint sets... :03/30,21:39:13
finished constructing disjoint sets... :03/30,21:39:13
finished constructing SC and ST arrays... :03/30,21:39:13
constructing EUMAps array...
round 1/4...
03/30,21:39:13
MLE finished...
FPKMfinal finished...
round 2/4...
03/30,21:39:13
MLE finished...
FPKMfinal finished...
round 3/4...
03/30,21:39:13
MLE finished...
FPKMfinal finished...
round 4/4...
03/30,21:39:13
MLE finished...
FPKMfinal finished...
computing effective length for read count inference...
03/30,21:39:13
printing FPKM file...
Total inferred readcount=756167
Complete: Output file :
out/out.0.fpkm
out/out.0.fraglength_effect
03/30,21:39:13
freeing rsh array ... :03/30,21:39:13
```

It finished in 7 seconds.

Looking at the results:  

```
[ec2-user@ip-172-31-54-214 ~]$ ls out
out.0.fpkm out.0.fraglength_effect
[ec2-user@ip-172-31-54-214 ~]$ head out/out.0.fpkm
transcriptID FPKM sd.of.FPKM eff.length iReadcount iReadcount.int TPM
ENSVPAT00000007931 108.808724 0.000000 474.005901 39.000000 39 101.419067
ENSVPAT00000004546 0.000000 0.000000 0.000000 0.000000 0 0.000000
ENSVPAT00000003367 64.585302 0.000000 1720.000000 84.000000 84 60.199043
ENSVPAT00000009296 128.328423 0.000000 608.011802 59.000000 59 119.613102
ENSVPAT00000005096 148.305198 0.000000 107.005901 12.000000 12 138.233170
ENSVPAT00000002858 113.236203 0.000000 327.005901 28.000000 28 105.545858
ENSVPAT00000000004 161.578276 0.000000 556.555906 68.000000 68 150.604819
ENSVPAT00000002500 63.444933 0.000000 1605.005901 77.000000 77 59.136122
ENSVPAT00000009648 167.863492 0.000000 646.011802 82.000000 82 156.463179
```

Yay, looks fine!
 
# Conclusion
I successfully created an Amazon Linux EC2 (VM) instance on Amazon Cloud, sshed from orchestra and compbio, copied files from orchestra to the EC2 instance, and ran EMSAR on the instance.
 
# Note
For those who also want to test the same thing, you can download emsar and the Vicugna (alpaca) sample files from https://github.com/parklab/emsar/archive/master.zip
