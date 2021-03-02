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

 
### Step 2. Install Docker and 
To install docker I followed the commands from [this](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04) guide. 
1. First I updated all the packages with the command `sudo apt update`. 
2. Next I installed some packages which would let APT use packages over HTTPS with the command `sudo apt install apt-transport-https ca-certificates curl software-properties-common`. 
3. Then I added a docker key to my system with the command `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
4. I added the Docker repository to the APT sources `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
5. Next I updated the package database `sudo apt update`
6. To make sure I was installing from the Docker repository instead of the `apt-cache policy docker-ce` This is what the output should look like

![techjournal_8PNG](https://user-images.githubusercontent.com/61421800/109710790-19889d00-7b6c-11eb-84de-671996dcc95a.PNG)

7. Next install docker with the command `sudo apt install docker-ce`
8. Make sure docker is running with the command `sudo systemctl status docker`
9. I didn't want to keep typing in sudo whenever I ran a docker command so I added my named account to to docker group with the command `sudo usermod -aG docker ${USER}`. Next I logged out and logged back into the account and then ran the id command to make sure I was apart of the docker group.

![techjournal_9PNG](https://user-images.githubusercontent.com/61421800/109711611-0b874c00-7b6d-11eb-9366-504101c727b1.PNG)

10. Now to install docker compose from the github page with the command `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
11. Next change the permissions of the file so it can be executed with the command `sudo chmod +x /usr/local/bin/docker-compose`

### Step 3. Install Webapp via docker 
Now to install a simple web app I utilized docker-compose, which made the process relatively simple. I download the container and all the necessary dependencies and ran the container with the command `docker run -d -P training/webapp python app.py`. Next checked which random port the application would run on as I would need to update the firewall settings to allow mgmt01 or wks01 to connect. In my case I needed to open port 49155 on docker01. I had issues with the default firewall, `ufw` not working so I installed `firewalld` instead with the command `sudo apt-get install firewalld`. I disabled the other firewall with the command `sudo ufw disable`. Next I added port 49155 through the firewall with the command `add the port through the firewall with the command `sudo firewall-cmd --permanent --add-port=49155/tcp`. Now I could access the simple web app via port 49155.

![deliverable 9 - Copy](https://user-images.githubusercontent.com/61421800/109713752-9a956380-7b6f-11eb-8dde-35a8589ea633.PNG)


### Step 4. Install Wordpress via docker
Finally I installed wordpress using docker compose again. I utilized [this](https://docs.docker.com/compose/wordpress/ ) guide for the commands.
First I created a directory for my Wordpress container I called mine `my_wordpress`. Next I created the yaml file and according to the guide, I copied and pasted the values into my file. [Here](https://raw.githubusercontent.com/ecrawford-0/SYS265-tech-journal/main/docker-compose.yml) is a link to the yaml file I used. Here is a screenshot of the configuration as well

![techjournal_10PNG](https://user-images.githubusercontent.com/61421800/109714720-c238fb80-7b70-11eb-8c90-7fb1009e9078.PNG)

After I started up the container with the command `docker-compose up -d`. I did have an issue where it failed to setup ip tables. To fix this simply restart docker with the command `service docker restart`   

![techjournal_45PNG (3)](https://user-images.githubusercontent.com/61421800/109715366-87839300-7b71-11eb-8c7f-bff99aa0f8a3.PNG)

This should fix the issue and rerun the `docker-compose up -d` command again and browse to docker01:8000 and finish setting up wordpress. 

## Reflection of lab
For this week's lab using docker wasn't the hardest part surprisingly as there was only a few places where the command wouldn't work as expected. Instead most of the time troubleshooting was dealing with the differences in Ubuntu as I am more accustomed to CentOS. 

### differences between centOS and ubuntu 
One thing that really tripped me up was when I was first creating the named admin user for the machine I would use the command `sudo useradd emily` then set the password with the command `sudo passwd emily`, finally I would add the user to the wheel group with the command `sudo usermod -aG wheel emily` on CentOS. Although the process is a little different on Ubuntu. While you can add a user with the command `useradd` the issue is the username doesn't show up on the terminal and will look like this:

![image](https://user-images.githubusercontent.com/61421800/109591403-6e300780-7adb-11eb-8ce8-e7f3eb963cc7.png)

So to add a user which would have the name show up in the terminal I had to use the command `sudo adduser` I then filled out several prompts and eventually when logged in as the user my terminal would look like this:

![techjournal_7PNG](https://user-images.githubusercontent.com/61421800/109591635-e0085100-7adb-11eb-9433-10fe630fcd81.PNG)

To add the user to the admin group in Ubuntu, I added my account to the sudo group instead of the wheel group in CentOS. I used the command `sudo usermod -aG sudo emily`. Another difference in Ubuntu vs CentOS that was a challenge was the firewall. In centOS the default firewall is firewalld while the default firewall in Ubuntu is ufw, and is off by default. I was having difficulties with the default firewall, so I simply disabled it and installed firewalld and used the firewall-cmd commands and everything worked as expected.
 
***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-4">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-6 "> next ➡️  </a>
</p>
