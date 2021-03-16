# Lab Summary


In this week's the focus was on automating the process of downloading services and software using ansible. For this lab, the machines nmon01, web01, and docker01 were retired and three new machines were added called controller-emily, ansible1-emily, and ansible2-emily. Controller was used to control ansible1, ansbile2, as well mgmt01 and wks01. 


## New Machine setup:
| hostname  | ip address and submask | gateway  |    dns   | Network Adapter 1  | OS |
| --------- |  ---------   | -------- | -------- | ----------------   | ----------- | 
| controller-emily|  10.0.5.90/24 | 10.0.5.2 | 10.0.5.5 | LAN              | ubuntu |
| ansible1-emily|  10.0.5.91/24 | 10.0.5.2 | 10.0.5.5 | LAN              | centOS7  | 



## Steps taken in lab
### Part 1. Installing and using git
## Part 2: securing SSH
***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-5">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-7 "> next ➡️  </a>
</p>

controller - ubuntu v.20.04.1 server
ansible 1 - centOS7
ansible 2 - centOS8

login to all the machines

on ubuntu
- sudo -i 
- adduser emily
- usermod -aG sudo emily
- adduser deployer
- usermod -aG wudo deployer

-change hostname by changing the files /etc/hosts as well as /etc/cloud/cloud.cfg
- then run command hostnamectl set-hostname controller-emily
- then log out and notice new changes to hostname

- then did networking, I didn't want to retype the config file so I cloned my git repo and pulled the file 00-installer-config.yaml and changed the file so the ip and interface was correct and placed the file 

on ansible1
- useradd deployer
- usermod -aG wheel deployer
- nmtui, change network settings and hostname
- systemctl restart network

on ansible 2
- useradd deployer 
- usermod -aG deployer
- nmtui 
- sudo nmcli connection down ens192 && sudo nmcli connection up ens192


Then on mgmt01 login to controller
- install ansible
- on ansible1 and ansible2 change the file at /etc/sudoers.d/sys265 so that deployer can elevate to sudo without entering their password
- then go back on controller and login as deployer generate a RSA key pair use the command `ssh-keygen -t rsa`, in the prompt it will ask for a password, make sure to enter a strong passphrase . Next I copied the public key to both machines using the command `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@ansible1-emily` and `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@ansible2-emily` 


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


