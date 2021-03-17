# Lab Summary


In this week's the focus was on automating the process of downloading services and software using ansible. For this lab, the machines nmon01, web01, and docker01 were retired and three new machines were added called controller-emily, ansible1-emily, and ansible2-emily. Controller was used to control ansible1, ansbile2, as well mgmt01 and wks01. 


## New Machine setup:
| hostname  | ip address and submask | gateway  |    dns  server | search domains  | OS |
| --------- |  ---------   | -------- | -------- | ----------------   | ----------- | 
| controller-emily|  10.0.5.90/24 | 10.0.5.2 | 10.0.5.5 | emily.local              | ubuntu |
| ansible1-emily|  10.0.5.91/24 | 10.0.5.2 | 10.0.5.5 | emily.local              | centOS7  | 
| ansible2-emily|  10.0.5.92/24 | 10.0.5.2 | 10.0.5.5 | emily.local              | centOS8 |

## Steps taken in lab

### Step 1. Setting up new machines 
For this first step, I had to set the hostname from the default value, set static ips for all machines, create named sudo accounts, as well as updating my dns records to include my new machines. First I configured my ubuntu machine. I logged in and created 2 accounts one called `emily` and the other called `deployer`. I used the command `sudo adduser emily` and `sudo adduser deployer`, then I added both accounts to the sudo group with the commands `sudo usermod -aG sudo emily` and `sudo usermod -aG sudo deployer`. Next I changed the hostname from the default value to `contoller-emily`. I edited the  hosts file located at [/etc/hosts](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/hosts) so it looks like the following screenshot

![tech-journal-1](https://user-images.githubusercontent.com/61421800/111329424-80668580-8645-11eb-9f9b-01cbcb047ea4.PNG)

Next I changed the file located at [/etc/cloud/cloud.cfg](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/cloud.cfg) so that the hostname will be preserved and the file will look like the following:

![tech-journal-2](https://user-images.githubusercontent.com/61421800/111331968-c7557a80-8647-11eb-8086-4b3ced81dce1.PNG)

Finally I ran command `hostnamectl set-hostname controller-emily`. Then I logged out and logged back into the machine and the new hostname was applied. Next to configure the networking, I simply reused the 00-installer-config.yml file I uploaded to my git repo, so I downloaded the file modified the file so it looks like the screenshot below, and placed the file in the location [/etc/netplan/00-installer-config.yaml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/00-installer-config.yaml)  then to apply the changes I ran the command `sudo netplan apply`

![tech-journal-3](https://user-images.githubusercontent.com/61421800/111333233-e1438d00-8648-11eb-95ce-831c352e5a09.PNG)

Next I moved on to configuring ansible1. I added a sudo user called deployer with the command `sudo useradd deployer`, then I added them to the wheel group with the command `sudo usermod -aG wheel deployer`. Next to change the network settings and hostname I used nmtui and set the ip address, gateway, dns server, search domain, and hostname so it reflects the [table]() above. To apply the changes I ran the command `sudo systemctl restart network`

Next I configured ansible2, the process was very similar to setting up on ansible1, except for a few changes. I added a new user called deployer with the  command `useradd deployer`, then I added them to the wheel group with the command `usermod -aG wheel deployer`. Then I used nmtui and changed the network settings and set the hostname to reflect the [table]() above. To apply the network changes I ran the command `sudo nmcli connection down ens192 && sudo nmcli connection up ens192`. To apply the hostname changes, I simply logged out and logged back in. 

Finally I added DNS records for ansible1, ansible2, and deployer via mgmt01. 

![tech-journal-4](https://user-images.githubusercontent.com/61421800/111335994-37b1cb00-864b-11eb-9561-69715469285f.PNG)


### Part 2. Install ansible and setup passwordless ssh using RSA keys
Now all the machines are properly setup and networked, ansible can be installed on controller with the command `sudo apt install ansible`. Next I created a file at [/etc/sudoers.d/sys265](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/ansible1/sys265) on both ansible1, and ansible2 so that when using a sudo command as deployer, it won't ask to enter deployer's password. 

![tech-journal-5](https://user-images.githubusercontent.com/61421800/111338004-f4585c00-864c-11eb-9bd8-eae81bb3bde2.PNG)

Next to allow controller to ssh to ansible1 and ansible2, I first have to create a public and private RSA key pair. On controller I created an RSA keypair with the command `ssh-geygen -t rsa`, and I created a passphrase for the key

![deployer-generate-rsa-password](https://user-images.githubusercontent.com/61421800/111338749-8fe9cc80-864d-11eb-971c-4e3f437b175f.PNG)

Next I copied the public key to both machines using the command `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@ansible1-emily` and `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@ansible2-emily` 

![copy rsa-key](https://user-images.githubusercontent.com/61421800/111339170-eeaf4600-864d-11eb-9e9d-177c7ee52ba2.PNG)

Now I could ssh to deployer@ansible1 or deployer@ansible2 using the rsa passphrase instead of deployer's password, but to ssh without even entering the rsa passphrase I used ssh-agent, which can decrypt my private key for several hours. First on controller I would run the command `eval $(ssh-agent)` the output will be Agent pid followed by the pid, which will change. Then run the command `ssh-add -t 14400` the command will ask for the rsa passphrase, and will allow me to ssh into deployer@ansible1 or deployer@ansible2 without entering the passphrase for 4 hours. 

![tech-journal-6](https://user-images.githubusercontent.com/61421800/111341088-924d2600-864f-11eb-8334-ae4677e2480d.PNG) 

### Part 3. Running commands on multiple systems with ansible
Now ansible can be used to push out a single command to multiple computers, but first I created an ansible folder, and inside the folder, a file called inventory.txt, finally I created folder called roles which is empty. In the inventory file I added the ansible1-emily and ansible2-emily, so the file looks like the screenshot below  

Then I ran some commands using ansible to push any simple command such as  id or uptime to both ansible1 and ansible2. The syntax is as follows `ansible [the hosts to run the command on, can be the value 'all' or a designated group -a [the command to run] inventory.txt` Besides running ansible on all the hosts in the inventory file, groups can be designated in the inventory file and when running the ansible command, a group can designated and commands will only be run on the hosts apart of a certain group. The screenshot below first shows the commands id and uptime being run on ansible1 and ansible2, as they are all the hosts designated in the inventory.txt file. Then I edit the inventory.txt file and create a group called webmin and then add ansible2 to the group. When I run ansible command, it runs the command id and uptime to ansible2 only. 
 
![tech-journal-7](https://user-images.githubusercontent.com/61421800/111400136-11b51680-869d-11eb-8b19-a006cb03ad75.PNG)

### Part 4. Installing custom roles using Ansible-galaxy 

Besides just running simple commands like ping or id, ansible can be used to perform more complex actions like downloading and configuring a new service using ansible roles. For this lab I downloaded ansible roles other users created on ansible galaxy. The first role I installed was webmin, which is a    
web-based monitoring tool. I used the command `ansible-galaxy install seuadmin.webmin -p roles/` the -p roles/ indicates the location of where the role will be installed. Now that I installed the role, I have to create a ansible playbook, I named mine webmin.yml and it is located in [/home/deployer/ansible/roles]()



### Part 5. Ansible on Windows 
***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-6">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-8 "> next ➡️  </a>
</p>



login to all the machines


with a passphrase then copy the public keys to the 


after when installing the custom playbook I installed nextcloud
- first on controller, installed the role with command `ansible-galaxy install rbicker.nextcloud -p roles/
- then changed the inventory file so that ansible1 was part of the nextcloud group 
- Then I created the file located at roles/nextcloud.yml
- finally I ran the playbook with the command `ansible-playbook -i inventory.txt 
- then I sshed onto deployer@ansible1
- I added port 443 through firewall with command `sudo firewall-cmd --add-port=443/tcp --permanent`
- Then I reloaded the firewall with the command `sudo firewall-cmd --reload
- Then I changed the file at /var/www/nextcloud/config/config.php and changed it so asible1-emily was a trusted domain
- Next I restarted the nginx service with the command `systemctl restart nginx`


