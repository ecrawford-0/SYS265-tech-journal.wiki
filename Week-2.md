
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

## install snmap client on non01 via shh connection from mgmt01
run command `sudo yum isntall net-snmap-utils`

test this works by typing in command `snmpwalk -Os -c SYS265 -v2c fw01-emily system`

## install snmpd (snmp server on web01)
`sudo yum install net-snmp-utils net-snmp`
make a copy of the default configurations and create a new configuration file. I simply moved the file the /etc/snmp/ and I created a new file in its place

change the file /etc/snmp/snmd.conf so it looks like this

com2sec myNetwork 10.0.5.0/24 SYS265

group myROGroup v2c myNetwork

view all included .1 80

access myROGroup "" any noauth exact all none none 


save file and enable service with command `sudo systemctl enable snmpd` then start service with command `sudo systemctl start snmpd`. To check its running use command `sudo systemctl status snmpd`.

Now allow the service through the firewall with the command `firewall-cmd --permanent --add-service=snmp` reload firewall with command `firewall-cmd --reload`

on nmon run command `snmpwalk -Os -c SYS265 -v2c nmon1-emily system`

## install snmp service on ad01
on mgmt01 open server manager -> right-click ad01 -> add roles and features -> under features select `SNMP Service`

## install snmp tools on mgmt01

on mgmt01 open server manager -> right-click mgmt01 -> add roles and features -> under features select `SNMP Tools`

## enable remote management on ad01
on mgmt01 server manager -> right click -> Windows Powershell -> enter command `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management: -Enabled True

right-click ad01-> Computer management

## snmp service security properties on ad01
right-click ad01-> Computer management -> Services and Applications -> Services -> SNMP -> properties -> security tab -> add SYS265 community string -> add nmon01 as host -> remove local host -> restart service

on nmon01 run `snmpwalk -Os -c SYS265 -v2c ad01-emily system`



## How to add DHCP to FS01:
1. on mgmt Server Manager -> All Servers -> right-click AD01 -> Add Roles and Features -> Under Server Roles select DHCP Server -> Under Features tab -> Remote Server Admin Tools -> Role Administration Tools -> select DHCP Server Tools -> Install
2. After DHCP is done installing on ad01 -> click flag about "Post-deployment Configuration" -> click Complete DHCP configuration as shown in screenshot below:

3. leave `Emily\emily.crawford-adm` for User Name and click commit

4. go back to Server Manager -> All Servers -> right-click ad02 -> Add Roles and Features Under Server Roles -> DHCP Server -> Under Features tab -> Remote Server Admin Tools -> Role Administration Tools -> select DHCP Server Tools -> Install
commit -adm acount 


5. After DHCP Server Tools are installed go to FS01, right-click -> select DHCP manager
6. Under IPv4 -> Actions -> select "New Scope"
7. give the scope a name, such as emily.local scope
8. set start ip address to `10.0.5.150` and end ip address `10.0.5.175`
9. set subnet mask to `255.255.255.0`
10. skip ip ranges to exclude
11. decrease lease duration from 8 days to 1 day
12. select Yes, I want to configure these options now
13. set router address to `10.0.5.2` 
14. Where it says server name enter `ad01` -> click resolve, it should add the ip address 10.0.5.8
15. skip WNS Servers
16. select Yes, I want to activate this scope now
17. Finish wizard
18. Now go back to wks01 and select `Obtain an IP address automatically` and `Obtain DNS server address automatically`, and running ipconfig /all should show wks01 is using an ip address given by the dhcp server, ad01.

on wks01 -> control panel -> network and internet -> network and sharing center -> click ethernet0 -> properties -> scroll to where it says Internet Protocol Version 4 (TCP/IPv4) -> right click -> select obtain an ip address automatically

on cmd type ipconfig /renew to get new ip address


