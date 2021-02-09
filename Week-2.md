# Lab Summary
In this week's lab I set up Simple Network Management Protocol services (SNMP) on fw01, ad01, and a new machine web01. Then on another machine, nmon01, I configured to monitor the network and allow it to query for SNMP information on fw01, ad01, and web01. I also set up dhcp on ad01.  

## New computer configurations:

| hostname  | ip address and submask | gateway  |    dns   | search domain | 
| --------- |  ---------   | -------- | -------- |  ---------- | 
|wks01-emily|  (10.0.5.150)provided by dhcp server |  (10.0.5.2)provided by dhcp server  |  (10.0.5.5)provided by dhcp server| N/A |
| web01-emily| 10.0.5.200/24 | 10.0.5.2 | 10.0.5.5|  emily.local |
| nmon-emily| 10.0.5.11/24 | 10.0.5.2 | 10.0.5.5| emily.local | 


## Steps taken in lab
There were several small steps I took in this lab, first I set up the new machine web01, then I enabled SNMP on fw01. Next I configured the new machine nmon01 and installed the SNMPD service on web01. Next I installed the SNMP service on ad01 and installed the SNMP tools on mgmt01 and configured everything.

### Step 1. Configure web01 and enable SNMP on fw01 

To configure web01, I connected the network interface to the local LAN and then used nmtui to configure the network settings so they follow the table above on New computer configurations. I then proceeded to set the hostname to web01-emily, and I ran the command `systemctl restart network`. I also added a named power user to web01. First I created the user `emily` with the command `useradd emily`. I created a password for the account with the command `passed emily`. Finally I added the user to the wheel group which is the administrator group in CentOS, with the command `usermod -aG wheel emily`. Finally I set dns records for web01.
 
Now to install and configure snmp on fw01, I utilized the web gui. I logged into wks01, and navigated to 10.0.5.2 in the browser and logged in to the administrator account. Under Services select SNMP, make sure SNMP is enabled, leave pulling port as 161, set the system location to a value, set system contact to self, change community string from "public" to something else, finally bind interface to LAN only. To restart the service click the symbol at the top. 
![techjournal-fw01-restart-nmtui](https://user-images.githubusercontent.com/61421800/107389018-67a60580-6ac4-11eb-9ae6-200971df8730.PNG)

### Step 2. Configure nmon and install snmpd on web01

To setup nmon01 I took the same steps to setup web01, by using nmtui to configure the network to match the table above on New computer configuration, I also added a power user called emily in the same way as I did on web01. In addition to all this, I disabled RootLogin via ssh. To do so I changed the file /etc/ssh/sshd_config, and I changed the value of `PermitRootLogin` from `yes` to `no`, and saved the file. 
![techjournal-secure-ssh](https://user-images.githubusercontent.com/61421800/107390059-4eea1f80-6ac5-11eb-9a15-91f17369fdc9.PNG)
Finally I restarted ssh with the command `systemctl restart sshd.service`


## install snmap client on non01 via shh connection from mgmt01
run command `sudo yum install net-snmap-utils`

test this works by typing in command `snmpwalk -Os -c SYS265 -v2c fw01-emily system`
(make sure the community string is correct and there isn't any extra spaces)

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



## New tech terms and more:
**Containerization**
 ([_Containerization_](https://www.ibm.com/cloud/learn/containerization))

**Agile Operations:**
[("Why and How...")](https://www.agilest.org/agile-project-management/agile-operations/#:~:text=Agile%20Operations%20is%20the%20use,maintenance%20of%20a%20software%20system.&text=At%20the%20very%20least%2C%20Agile,a%20changing%20and%20uncertain%20environment.).

**Distributed Computing:**
[("Distributed Computing for...")](https://www.ionos.com/digitalguide/server/know-how/what-is-distributed-computing/).

***
Sources:

_Containerization_. https://www.ibm.com/cloud/learn/containerization. Accessed 3 Feb. 2021.


“Distributed Computing for Efficient Digital Infrastructures.” _IONOS Digitalguide,_ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.ionos.com/digitalguide/server/know-how/what-is-distributed-computing/. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Accessed 3 Feb. 2021.

“Why and How to Shift to an Agile Operation Environment.” _Agilest®,_ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://www.agilest.org/agile-project-management/agile-operations/. Accessed 3 Feb. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2021.

***

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-3"> next ➡️  </a>
</p>


