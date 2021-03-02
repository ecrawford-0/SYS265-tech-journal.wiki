# Lab Summary
For this week's lab I setup a new machine called docker01 which was an ubuntu 20.4 server. I installed docker onto the machine as well as docker-compose. Finally I installed 2 web apps.
 
## New Machine setup:
| hostname  | ip address and submask | gateway  |    dns   | Network Adapter 1  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
docker01-emily|  10.0.5.12/24 | 10.0.5.2 | 10.0.5.5 | LAN              | 

## Steps taken in lab
First I had to network the ubuntu machine as well as changing the hostname from the default value to docker01-emily. 
### Step 1. Networking and rename machine
First I had to change the network adapter from the WAN to the LAN, then I logged into the machine with the user champuser. Next I had to set a static ip address for the machine. I configured the file located at `/etc/netplan/00-installer-config.yaml`. So that it looks like the screenshot below. When writing the yaml file don't use tabs and instead use spaces.
![techjournal_1](https://user-images.githubusercontent.com/61421800/109588093-2f4b8300-7ad6-11eb-92fc-1001158f38cf.PNG)

After I saved the file and then ran the command `sudo netplan apply` to apply the changes. I then double checked that the ip address was set with the command `ip addr`, and it was a success as shown in the screenshot below.

![techjournal_2](https://user-images.githubusercontent.com/61421800/109592819-e8fa2200-7add-11eb-86b0-9410442d5af7.PNG)

Now the networking is up, I have to set the hostname for the machine to docker01-emily. To do this I have to change two files and run one command. The first file I modified was located at `/etc/cloud/cloud.cfg` I changed where the value of `preserve_hostname` to true.
![techjournal_3](https://user-images.githubusercontent.com/61421800/109593123-69b91e00-7ade-11eb-9715-9bf176235c46.PNG)

Next I edited the file located at `/etc/hosts` and on the second line changed it from ubuntu to the new hostname of `docker01-emily`. 
![techjournal_4](https://user-images.githubusercontent.com/61421800/109593355-c9172e00-7ade-11eb-811e-5898239f6793.PNG)

Finally I ran the command `sudo hostnamectl set-hostname docker01-emily`. Then I logged out and logged back in and the hostname was changed. At this point I also added an A record and PTR record to DNS on mgmt01. Next I added a named admin user with the command `sudo adduser emily`. I then added them to the admin group with the command `sudo usermod -aG sudo emily`. To secure ssh I edited the file located at `/etc/ssh/sshd_config` and where it said `PermitRootLogin` I changed it from a `yes` to a `no`. I saved the file and restarted the service with the command `systemctl restart sshd.service`. Finally the machine is setup and ready to have docker installed.

 
### Step 2. Install Docker and Docker Compose
To install docker I followed the commands from [this](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) guide. 
1. First I updated all the packages with the command `sudo apt update`. 
2. Next I installed some packages which would let APT use packages over HTTPS with the command `sudo apt install apt-transport-https ca-certificates curl software-properties-common`. 
3. Then I added a docker key to my system with the command `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. I added the Docker repository to the APT sources `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
5. Next I updated the package database `sudo apt update`
6. To make sure I was installing from the Docker repository instead of the `apt-cache policy docker-ce`

7.

### Step 3. Install Webapp via docker 

### Step 4. Install Wordpress via docker

## Reflection of lab

## differences between centOS and ubuntu 
One thing that really tripped me up was when I was first creating the named admin user for the machine I would use the command `sudo useradd emily` then set the password with the command `sudo passwd emily`, finally I would add the user to the wheel group with the command `sudo usermod -aG wheel emily` on CentOS. Although the process is a little different on Ubuntu. While you can add a user with the command `useradd` the issue is the username doesn't show up on the terminal and will look like this:

![image](https://user-images.githubusercontent.com/61421800/109591403-6e300780-7adb-11eb-8ce8-e7f3eb963cc7.png)

So to add a user which would have the name show up in the terminal I had to use the command `sudo adduser` I then filled out several prompts and eventually when logged in as the user my terminal would look like this:

![techjournal_7PNG](https://user-images.githubusercontent.com/61421800/109591635-e0085100-7adb-11eb-9433-10fe630fcd81.PNG)

Another difference in Ubuntu vs CentOS that was a challenge was the firewall. In centOS the default firewall is firewalld while the default firewall in Ubuntu is ufw, and is off by default. 
 
***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-4">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-6 "> next ➡️  </a>
</p>



## unrefined notes
# install Docker
follow the exact commands from the guide: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 
on steps 1-3

# install composer
follow the exact commands from the guide: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04 on step 1

# docker web app
1. let port through (in my case it was port 49155)
2. installed firewalld with command `sudo apt-get install firewalld`
3. disable the default firewall with the command `sudo ufw disable`
4. add the port through the firewall with the command `sudo firewall-cmd --permanent --add-port=49155/tcp`
5. browse to docker01-emily:49155 and it should be a success

# wordpress docker
1. use this guide: https://docs.docker.com/compose/wordpress/ 
2. I was having an issue when running the command docker-compose up -d, [insert screenshot] to fix it I simply restarted docker, and reran the command and it worked.
