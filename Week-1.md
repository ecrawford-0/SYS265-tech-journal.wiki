
# Lab Summary
This was the first week, and for the lab I set up my environment so hada small working network with DNS and ADDS.I configured the machines, fw01, wks01, ad01, and mgmt01. I set up the firewall fw01, between my local LAN and the class's WAN. I then set up wks01 was just a workstation joined it to the emily.local domain after configuring ad01. Finally I configured mgmt01 to manage ad01 using a gui and setup DNS and ADDs. 
    
## Computer configurations:
**WAN and LAN Configuration**
|        | assigned interfaces |  configure with DHCP?  | Ip address      | Subnet Mask  | Upstream LAN gateway? | enable IPv6 configuration? | enable LAN DHCP Server?| revert to HTTP?| 
| ------ | -----------------   | ---------------------- | --------------- | ------------ | --------------------  |------------------------ | ----| ---|
|  WAN   |  em0                |  no                    |  10.0.17.106/24 |  24          |  10.0.17.2            |no                       | no  | no |
|  LAN   |  em1                |  no                    |  10.0.5.2/24    |  24          |       n/a             |no                        |  no| no |
## 


| hostname  | ip address  | gateway  |    dns   | Network Adapter 1  | Network Adapter 2 | 
| --------- |  ---------   | -------- | -------- | ----------------   | ----------------- | 
| fw01-emily|  10.0.5.2/24 | 10.0.5.2 | 10.0.5.5 | WAN                | LAN               |
|wks01-emily|  10.0.5.100/24 | 10.0.5.2 | 10.0.5.5 | LAN                | N/A               |
| ad01-emily|  10.0.5.5/24 | 10.0.5.2 | N/A| LAN                | N/A               |
| mgmt01-emily| 10.0.5.10/24 | 10.0.5.2 | 10.0.5.5| LAN                | N/A               |

## Steps taken in lab
There were three major parts to the lab. All machines were powered on and were cabled appropriately to have the Network Adapters connected correctly as shown in the table above.
 
### Step 1. fw01 setup and wks01
In the first I had to setup the firewall fw01, which was a linux machine running pfsense. 
### Step 2. ad01 and setup of emily.local domain

### Step 3. mgmt01 and installation of ADDS and DNS  

  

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

 

