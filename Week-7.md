For this lab, the machines nmon01, web01, and docker01 were retired and three new machines were added called controller-emily, ansible1-emily, and ansible2-emily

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




