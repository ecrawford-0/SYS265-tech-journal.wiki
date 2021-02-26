## unrefined notes
1. change net adapter from the wan to the lan
2. login with default credentials 
3. edit the file /etc/netplan/00-installer-config.yaml
4. after making the changes run the command `sudo netplan apply`
5. to check the ip address is set run the command `ip addr`
6. change the file /etc/cloud/cloud.cf file and change preserve_hosts is `true`
7. edit the /etc/hosts file
8.`sudo hostnamectl set-hostname docker01-emily`

# add named admin account 
1.`sudo adduser emily`
2.`sudo usermod -aG sudo emily`
4.`sudo usermod -aG adm emily`

# secure ssh
1. edit the file /etc/ssh/sshd_config
2. where it says PermitRootLogin replace the value to "no"
3. save and exit
4. restart ssh service with command systemctl restart sshd.service

# install Docker
follow the exact commands from the guide: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04 
on steps 1-3

# install composer
follow the exact commands from the guide: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04 on step 1

# docker web app
1. let port through (in my case it was port 49153)
2. use command `sudo ufw enable`
3. `sudo ufw allow 49153/tcp`
4. `sudo ufw reload`
5. `sudo ufw status`