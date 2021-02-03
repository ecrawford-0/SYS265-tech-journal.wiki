
# Lab Summary
This was the first week, and for the lab I set up my environment so hada small working network with DNS and ADDS.I configured the machines, fw01, wks01, ad01, and mgmt01. I set up the firewall fw01, between my local LAN and the class's WAN. I then set up wks01 was just a workstation joined it to the emily.local domain after configuring ad01. Finally I configured mgmt01 to manage ad01 using a gui and setup DNS and ADDs. 
    
## Computer configurations:
**WAN and LAN Configuration**
|        | assigned interfaces |  configure with DHCP?  | Ip address      | Subnet Mask  | Upstream LAN gateway? | enable IPv6 configuration? | enable LAN DHCP Server?| revert to HTTP?| 
| ------ | -----------------   | ---------------------- | --------------- | ------------ | --------------------  |------------------------ | ----| ---|
|  WAN   |  em0                |  no                    |  10.0.17.106 |  24          |  10.0.17.2            |no                       | no  | no |
|  LAN   |  em1                |  no                    |  10.0.5.2    |  24          |       n/a             |no                        |  no| no |
## 

Computer network configurations
| hostname  | ip address and submask | gateway  |    dns   | Network Adapter 1  | Network Adapter 2 | 
| --------- |  ---------   | -------- | -------- | ----------------   | ----------------- | 
| fw01-emily|  10.0.5.2/24 | 10.0.5.2 | 10.0.5.5 | WAN                | LAN               |
|wks01-emily|  10.0.5.100/24 | 10.0.5.2 | 10.0.5.5 | LAN                | N/A               |
| ad01-emily|  10.0.5.5/24 | 10.0.5.2 | 10.0.5.2| LAN                | N/A               |
| mgmt01-emily| 10.0.5.10/24 | 10.0.5.2 | 10.0.5.5| LAN                | N/A               |

## Steps taken in lab
There were three major parts to the lab. All machines were powered on and were cabled appropriately to have the Network Adapters connected correctly as shown in the table above on computer network configurations.

### Step 1. fw01 setup and wks01

In the first I had to setup the firewall fw01, which was a linux machine running pfsense. Next I assigned the WAN interface as em0 and the LAN interface as em1. Then I set the interface ip addresses which are shown in the table above on WAN and LAN configuration. To finish setting up the firewall I had to go wks01. Although I created a named administrator, and manually set the ip address, subnet mask, and prefered dns to match the table below. At this time the dns server is not setup so I set the dns server to the firewall's ip address.

| ip address  | gateway  |    dns    | 
|  ---------   | -------- | -------- | 
|  10.0.5.2/24 | 10.0.5.2 | 10.0.5.2 |

Now I can access the firewall and navigated to 10.0.5.2 via a web browser and set the hostname as `fw01-emily`, domain as `emily.local`, and the primary DNS server as `8.8.8.8`.

### Step 2. ad01 and setup of emily.local domain
In the second step I configured ad01, which is a windows server core machine with no gui interface. I used sconfig to configure the network settings as shown in the table above on computer network configurations. Next using powershell, I installed active directory using the command ` Install-WindowsFeautre AD-Domain-Services -IncludeManagementTools 
`and created the domain `emily.local`. Using the command ` Install-ADDSForest -DomainName emily.local`

To join wks01 to the emily.local domain, I first changed the ip address of the dns server from `10.0.5.2` which is the firewall to `10.0.5.5` which is ad01. Next I went onto wks01 and under control panel-> System and Security -> System -> Computer name, domain, and workgroup and changed it from `workgroup` to member of domain emily. To allow wks01 to join the emily.local domain, I entered the credentials for the default administrator account and password of ad01, as it was a domain administrator now. At this point wks01 was apart of the domain.

### Step 3. mgmt01 and installation of ADDS and DNS  
Mgmt01 is the last machine which needed to be configured, and it is also a windows server core machine with a gui. Its purpose is to manage ad01 as it has a easy to read gui. I configured the network as it is shown in the table above labeled Computer network configurations. I then proceeded to join mgmt01 to the emily.local domain in the exact same manner described in previous step and logged in as the domain admin. On mgmt01 installed the `Remote Server Administration Tools`, `AD DS and AD LDS Tools`, `DHCP Server Tools`, `DNS Server Tools`, and the `File Service Tools` features. Then I added ad01 as a managed server. Next I added a normal domain user and named domain admin user in Active Directory Users and Computers. Below are the two accounts 
  
![techjournal-ADDS](https://user-images.githubusercontent.com/61421800/106799418-38f3df00-662d-11eb-97c0-b15aabf4b2e2.PNG)

Finally I setup DNS on ad01 via the gui on mgmt01, I added a reverse lookup zone for my network and created A records and PTR records for fw01, wks01, ad01, and mgmt01. 

## New tech terms and more:
**Containerization**
Containerization is a software development technique that involves encapsulating the software code and all its dependencies. This enables the code to run constantly on any infrastructure. Containerization was developed as an alternative to virtualization, as there could be issues transfer code from a linux virtual machine to the windows host machine. The container is abstracted away from the host machine, similar to how a virtual machine is separate from the host machine. There can be multiple containers on a single host system without impacting each other or the host. Containers are also more efficient than a virtual machine, since containers share the hosts operating system kernel and containers don't have their own OS adding overhead. There are several container engines, the most popular one being docker. Other alternatives include CoreOS, Mesos Containerizer, LXC Linux Containers, OpenVZ, and crio-d. ([Containerization](https://www.ibm.com/cloud/learn/containerization))

**Agile Operations:**
Agile is a philosophy of working, and agile operations follows the agile philosophy which is in some way different than a traditional waterfall work environment.
[link](https://www.agilest.org/agile-project-management/agile-operations/#:~:text=Agile%20Operations%20is%20the%20use,maintenance%20of%20a%20software%20system.&text=At%20the%20very%20least%2C%20Agile,a%20changing%20and%20uncertain%20environment.)

**Distributed Computing:**


***
Sources:

_Gateways— OPNsense Documentation_. https://docs.opnsense.org/manual/gateways.html. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Accessed 10 Sept. 2020.

_General Information — Comparison to Commercial Alternatives | PfSense Documentation_. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://docs.netgate.com/pfsense/en/latest/general/comparison-to-commercial-alternatives.html. Accessed 10 Sept. 2020.

“What Is a WAN? Wide-Area Network.” _Cisco_, 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.cisco.com/c/en/us/products/switches/what-is-a-wan-wide-area-network.html.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Accessed 10 Sept. 2020.

_What Is PfSense - Introduction to Open Source Router/Firewall Operating System_. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://teklager.se/en/pfsense-introduction-open-source-router-firewall/. Accessed 10 Sept. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2020.
***

<p align="right">
    <a href="https://github.com/ecrawford-0/tech-journal/wiki/SYS-255-Week-8"> next ➡️  </a>
</p>

 

