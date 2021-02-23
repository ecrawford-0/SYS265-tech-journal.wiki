download key
navigate to folder
connect to ec2 with command 
ssh ec-user@[the ip address] SYS265-SP.pem

to update all the software use the command `sudo yum update`
install python 3.8 with command 
sudo yum install python3


# Lab Summary
In this week's lab it is different than previous weeks as I setup a linux and windows machine on Amazon Web Services (AWS). I had to setup an amazon was educate t After creation of the machines I could connect to them over ssh or remote desktop but I needed to have the correct ssh keys to connect to the linux machine, and on the windows machine I needed to decrypt the administrator password using the correct key.   

## Machine setup:

| machine   |  instance type|   storage size  | key pair | security group | 
| --------- |  ---------     | --------        | -------- | ----- |
|Red Hat Enterprise Linux|  t2.micro |  10 GiB  |  SYS265-SP21 (newly created key)| sg-069d9fcc5946fda2b - launch-wizard-1 | 
| Windows 2019 Server| t2.micro | 30 GiB |SYS265-SP21 (same key from earlier)| sg-069d9fcc5946fda2b - launch-wizard-1 |


## Steps taken in lab
There were several small steps I took in this lab, first I created the Redhat instance, then I tested the firewall. Next I created a Windows Server 2019 Instance and connected to the Desktop via remote desktop.

### Step 1. Create RedHat instance and test firewall
To actually create the instances it was a relatively simple process from 

### Step 2. Create Windows 2019 instance and connect via RDP
 
## Reflection

***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-1">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-3# "> next ➡️  </a>
</p>

