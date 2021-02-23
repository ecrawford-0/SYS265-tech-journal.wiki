# Lab Summary
In this week's lab it was all about SNMP and setting it up on my network. The simple network management protocol is a protocol used for managing devices on a network. There are three versions of SNMP, versions 1 and 2 are not secure This is because the community string, which is like a password is sent in clear text across the network. The most recent version of SNMP is version 3, and it supports encryption, the only issue is that many older devices are not compatible with SNMP version 3. SNMP runs on port 161/udp. I set up Simple Network Management Protocol services (SNMP) on fw01, ad01, and a new machine web01. Then on another machine, nmon01, I configured to monitor the network and allow it to query for SNMP information on fw01, ad01, and web01. I also set up dhcp on ad01.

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

Finally I restarted ssh with the command `systemctl restart sshd.service`. Install the snmp client on nmon01, run the command `sudo yum install net-snmap-utils`. To test that everything is working up to this point run the command `snmpwalk -Os -c SYS265 -v2c fw01-emily system` (make sure the community string is correct and there isn't any extra spaces). 

To install the snmpd service or the snmp server on web01, run the command `sudo yum install net-snmp-utils net-snmp`. I wanted to make changes to the default configuration file, but I first made a copy of the original and saved it elsewhere. I change the file /etc/snmp/snmd.conf so it looks like this

        com2sec myNetwork 10.0.5.0/24 SYS265
        group myROGroup v2c myNetwork
        view all included .1 80
        access myROGroup "" any noauth exact all none none 

I saved the file and enabled service with command `sudo systemctl enable snmpd` then I started the service up with command `sudo systemctl start snmpd`. To check its running use command `sudo systemctl status snmpd`. On nmon I tested that snmp was working by running the command `snmpwalk -Os -c SYS265 -v2c web01-emily system`

### Step 3. configure ad01 and mgmt01
To install the snmp service on ad01, I used mgmt01 and opened service manager. I right-clicked ad01 and added roles and features, and under features, selected `SNMP Service`

![techjournal-ad01-install-snmp](https://user-images.githubusercontent.com/61421800/107392462-b43f1000-6ac7-11eb-849c-614234812007.PNG)

To install snmp tools on mgmt01 I used mgmt01 and opened service manager. I right-clicked mgmt01 and added roles and features, and under features, selected `SNMP Tools`

![techjournal-mgmt01-install-snmp](https://user-images.githubusercontent.com/61421800/107392708-f49e8e00-6ac7-11eb-9c22-b3a30be9e72e.PNG)

Now I enabled remote management on ad01 to continue configuring snmp on ad01. I invoked a windows powershell on ad01 via server manager on mgmt01 and entered the command `Set-NetFirewallRule -DisplayGroup "Remote Event Log Management: -Enabled True`. Now I can use computer management and selected Services and Applications. Select Services, then SNMP and click properties, under the security tab. Add the community string which was SYS265 for me. Then add nmon01 as host, remove the local host and restart the service. Now to test snmp is working on nmon01 run `snmpwalk -Os -c SYS265 -v2c ad01-emily system`.

## How to add DHCP to AD01:

On the server manager on mgmt01 add roles and features to ad01, on Server Roles Select DHCP server and install the DHCP server. Finish the post-deployment configuration. Install DHCP server tools on mgmt01 by adding roles and features, under features -> Remote Server Administration Tools -> Role Administration Tools -> DHCP server Tools. 

Now select DHCP manager for ad01 via the Server Manager on mtmt01, under IPv4 select actions, and select "New Scope". Give the scope a new name such as emily.local. Following the wizard, set the start ip address to `10.0.5.150` and end ip address `10.0.5.175`. Set the subnet mask to `255.255.255.0`. Set the subnet mask to 255.255.255.0. Set the  Skip where it says "Add Exclusions and Delay". Leave the lease as 8 days. Leave the check box for configure dhcp options now. Set the router as `10.0.5.2`.  Make sure in the Domain Name and DNS server step, that the parent domain is set and that 10.0.5.5 should be set for the dns server. Skip setting up the WINS Servers. And Finish with the wizard. 

Now go on wks01 go to the control panel, under network and internet select network and sharing center. Click ethernet select properties, scroll to where  
it says Internet Protocol Version 4 (TCP/IPv4), right click and select obtain an ip address automatically. Open a command prompt and type `ipconfig /renew` to receive the new ip address. 


## New tech terms and more:
**SNMP Traps:**

SNMP traps are alert messages sent from a device with SNMP enabled to the SNMP manager/server. SNMP traps are asynchronous messages meant to send significant issues or events to the SNMP manager. These messages are the main form of communication between the SNMP agent and SNMP manager. Most newer devices can send trap alerts on their own. For the older devices which are not compatible with SNMP a device has to be setup to convert convert messages to SNMP trap messages. For each version of SNMP there are trap messages which correspond to each version. Trap messages can be encoded and one method is to use granular traps. Each granular trap has a unique OID. One downside to SNMP traps is that after a SNMP trap message is sent, there is nothing to ensure the message has been received by the SNMP manager. Also because SNMP messages are asynchronous there isn't an automatic way to tell if a device is still online or not.([_SNMP Trap Basics_](https://www.dpstele.com/snmp/trap-basics.php))

**SNMP OID :**

The SNMP OID stands for Object Identifiers, and are used to identify each managed device and its status with a unique identifier and are in the MIB hierarchy. OID follows a tree like a string of numbers. An example OID would look like this: 1.3.6.1.4.1.2682.1.4.5.1.1.99.1.1.6. The first 6 numbers listed are the usually the same for every device. 

| number | explanation |
| ------ | ------------ | 
|   1    | This is the ISO and indicates this is a OID |
|  .3    | This is the ORG and specifies the organization which built the device |
|  .6    | This is the DOD as the Department of Defense created the Internet first | 
|  .1    | This is the value for internet to indicate all the communication will happen through the Internet| 
|  .4    | This value indicates this device was made by a private organization and not the government |
|  .1    | This indicates this device was made by a enterprise or business |  

The next 3 numbers are more about the manufacturer and type 
| number | explanation |
| ------ | ----------- |
| .2682  | This is the name of the organization who manufactured the device |
| .1     | This explains what type of device this is, in this case it is an alarm clock | 
| .4     | This indicates the device is a remote terminal unit |

The last 7 digits of the address report specific information about the device   
  
| number | explanation |
| ------ | ----------- |
|   .5   |  This indicates a discrete alarm point|
|   .1   |  specifies point in the device|
|   .1   |  port for this alarm point |
|   .99  |  address for this alarm point|
|   .1   |  display for the alarm point|
|   .1   |  alarm point number|
|   .6   |  state of the point|

[("SNMP MIB and OIDs")](https://www.netadmintools.com/snmp-mib-and-oids).

Below is a visualization of a OID tree

![OID tree](https://blog.paessler.com/hs-fs/hubfs/blog/archive/oid-tree-infographic-1.png?width=520&name=oid-tree-infographic-1.png)

**SNMP (MIB)**

The MIB or Management Information Base takes the OIDs and organizes them. MIB files are saved in files with the extensions _.my_, _.mib_, or _.txt_. Most of the time device manufacturers deliver any necessary MIB files with devices that support SNMP. MIBs are very helpful, since OIDs are typically very long and can be 40 or more tuples of digits. So the MIB helps as it provides a name, definition, and description of the object. It also includes any useful metadata. If ip addresses are like OIDs, then the MIB is like a DNS entry. [(Wittmann)](https://blog.paessler.com/snmp-monitoring-via-oids-mibs). Another interesting aspect about MIBs is that you can create custom MIBs as. For someone to create their own MIB, they need to know which objects to include in the MIB and make a list of desired objects and determine the place of the MIB in the OID hierarchy. The new MIB needs to be placed within tis own place on the tree so it won't conflict with the pre-existing MIB[("SNMP Protocol Architecture...")](https://www.comparitech.com/net-admin/snmp-mibs-oids-explained/). 

***
Sources:

“SNMP MIB and OIDs - What Are They and How Do They Work?” _Network Admin Tools_, 4 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Sept. 2019, https://www.netadmintools.com/snmp-mib-and-oids/.

“SNMP Protocol Architecture Guide: SNMP MIBs & SNMP OIDs Explained.” _Comparitech_, 23 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nov. 2018, https://www.comparitech.com/de/net-admin/snmp-mibs-oids-explained/.

_SNMP Trap Basics_. https://www.dpstele.com/snmp/trap-basics.php. Accessed 10 Feb. 2021.

Wittmann, Martina. _SNMP Explained: What You Must Know About Monitoring via MIB and_ 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _OIDs_. https://blog.paessler.com/snmp-monitoring-via-oids-mibs. Accessed 11 Feb. 2021.



***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-1">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-4# "> next ➡️  </a>
</p>


