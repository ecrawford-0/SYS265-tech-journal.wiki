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
1. let port through (in my case it was port 49155)
2. install firewalld with command `sudo apt-get install firewalld`
3. disable the default firewall with the command `sudo ufw disable`
4. add the port through the firewall with the command `sudo firewall-cmd --permanent --add-port=49155/tcp`
5. browse to docker01-emily:49155 and it should be a success

# wordpress docker
1. use this guide: https://docs.docker.com/compose/wordpress/ 
2. I was having an issue when running the command docker-compose up -d, [insert screenshot] to fix it I simply restarted docker, and reran the command and it worked.
