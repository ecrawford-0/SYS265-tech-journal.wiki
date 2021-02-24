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
To actually create the instances it was a relatively simple process, first I went to the AWS management console  and selected to Launch a virtual machine 
under the build a solution option

<img src="https://user-images.githubusercontent.com/61421800/108872552-47983b00-75c8-11eb-89be-be218734f59e.PNG">

For the Amazon Machine Image Image I selected Red Hat Enterprise Linux 8 (HVM), SSD Volume Type - ami-096fda3c22c1c990a (64-bit x86) / ami-0698b90665a2ddcf1 (64-bit Arm)

<img src="https://user-images.githubusercontent.com/61421800/108873760-74008700-75c9-11eb-962d-47d72b6c89ad.PNG">

I left the instance type as t2.micro which has 1 virtual CPU and 1 GiB of memory

<img src="https://user-images.githubusercontent.com/61421800/108874310-099c1680-75ca-11eb-9b74-edb2ca9b0f68.PNG">

For the steps 3-7, I left everything as the defaults and at the final step, when clicking launch I created a new key pair to access my machine. I named my private key SYS265-SP21, and downloaded it to my local machine. This is the most important step in the creation of of machine. As AWS has the public key and I am downloading the private key, and I need the private key to connect to the instance via ssh. It is very important to not lose the key, so I stored it in a place in a dedicated folder on my desktop where I would not delete the key.

<img src="https://user-images.githubusercontent.com/61421800/108875808-8ed3fb00-75cb-11eb-81e1-f2eaca5152c6.PNG" width=500>

### Step 2. Connect to RedHat machine and test firewall

Now that my key was downloaded I launched the instance and waited until the status was `running`, and opened a powershell terminal and navigated to the location of the key, `SYS265-SP21.pem` entered the command `ssh ec2-user@18.234.219.58 -i SYS265-SP21.pem`. Some things to note, is that you can only ssh in as e2-user and not root, if trying to login as root it will fail and the connection will close, also if the instance is turned off and turned back on it will have a new ip address. 
 
Now to test the firewall I installed python version 3.8.3, and used it to started up a simple http server running on port 9000. I then went back on the amazon console and under the Security tab of the instance I edited the inbound rules for the security group of my machine.

<img src="https://user-images.githubusercontent.com/61421800/108878690-85985d80-75ce-11eb-83df-fdab11fdb9a5.PNG">

After the firewall rules was added, the simple http server could be accessed via port 9000 by anyone. To make it so that not everyone can't access the web server change the source section from 0.0.0.0/0 to your ip address of the machine accessing the the http server. 

 
### Step 3. Create Windows 2019 instance 
The steps to create the Windows 2019 instance are extremely similar to the steps to create a RedHat instance. For the Amazon Machine Image (AMI), I selected Microsoft Server 2019 with Base Containers

<img src="https://user-images.githubusercontent.com/61421800/108879782-9a292580-75cf-11eb-8da6-138046790a4c.PNG">

For steps 2-5 I left everything as the defaults. On step 6 on configuring the security groups, instead of creating a new security group I used the same launch-wizard-1 security group, which is the same security group on the RedHat machine. 

<img src="https://user-images.githubusercontent.com/61421800/108880227-1459aa00-75d0-11eb-85ac-7b6eaffa0b41.PNG">

In the next step I launched the instance, but instead of creating a new key pair, I used the existing key pair SYS265-SP21 which I created earlier for the RedHat machine. This means that the key SYS265-SP21 can be used for accessing both the machines. 

<img src="https://user-images.githubusercontent.com/61421800/108880654-7dd9b880-75d0-11eb-93fa-75d480a8e2f0.PNG">

 
### Step 4. Connect to windows machine via RDP

To connect to the windows machine ssh can't be used and instead RDP or remote desktop protocol. First the firewall inbound rules have to edited to allow inbound RDP traffic. I added port 3389 open for inbound RDP traffic.

<img src="https://user-images.githubusercontent.com/61421800/109026860-33b70c80-768e-11eb-85c5-d800c56ba00c.PNG">

Now I can could connect to my windows machine, although I don't have the administrator password to actually login to the machine. To get the password, I need to use the SYS265-SP21.pem file to decrypt the administrator password. On the instance page, under Actions -> Security -> Get Windows password. I uploaded the private key, and was provided the password to the account.

<img src="https://user-images.githubusercontent.com/61421800/109028903-48949f80-7690-11eb-8ed9-7f959d3ff7a7.PNG">

## Reflection of lab

I thought overall the lab was straightforward I already had experience setting up a CentOS 8 virtual machine on AWS, so it was easier for me to create the virtual machines. Although it was new connecting to a windows machine and decrypting the password with my private key. This lab also helped in my understanding of how the public and private keys are used for connecting to the virtual machines. In terms of troubleshooting, I only had one issue where after I opened port 9000, on the RedHat machine to test the firewall. I couldn't connect to the webserver and got a 400 Bad request error. I wasn't exactly sure the cause but I turned off the instance and turned it back on and did the exact same steps and everything worked and I could access the webserver.

***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-2">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-5 "> next ➡️  </a>
</p>

