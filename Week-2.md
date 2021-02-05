
## configure web 01
used nmtui to config network settings
set config to manual
address: 10.0.5.200/24
gateway: 10.0.5.2
dns servers: 10.0.5.5
search domains: emily.local

set hostname to web01-emily

systemctl restart network


useradd emily
passwd emily
usermod -aG wheel emily


to install snmp 
on wks01 -> enter 10.0.5.2 in browser -> login -> click services -> select SNMP
enable the SNMP daemon 
leave pulling port as 161
set the system location
set system contact to self
change community string from "public" to "SYS265"
bind interface to LAN only


## config nmon01
used nmtui to config network settings
set config to manual
address: 10.0.5.11/24
gateway: 10.0.5.2
dns servers: 10.0.5.5
search domains: emily.local 
set hostname to nmon01-emily
systemctl restart network
## add power user to nmon01

useradd emily
passwd emily
usermod -aG wheel emily

Secure SSH
on nmon01 with sudo user
nano /etc/ssh/sshd_config -> change PermitRootLogin from yes to no 
save file
systemctl restart sshd.service

on mgmt01, add dns record

TO DO NEXT:
update firewall rule on nmon01 to allow snmp traffic through with firewall-cmd

