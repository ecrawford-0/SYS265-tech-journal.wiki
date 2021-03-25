# Week 8 Centos 8
For this week's lab it was relatively light, and I looked at some of Centos8's features including cockpit and using nmcli more. I also joined ansible2 to my emily.local domain and managed ansible1 from ansible2 over cockpit.

## New Machine setup:
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| ansible2-emily|  10.0.5.**234**/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |


## Steps taken in lab

The first step I took in the lab, was to secure ssh, by disabling the capability for someone to login via ssh with the root user on ansible2. To read more about securing ssh on centos machines read the article I made this week [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/secure-ssh). After ssh was secured, I changed the ip address from 10.0.5.92 to 10.0.5.234, to read more about nmcli I made an article this week [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/nmcli). Finally I setup cockpit on ansible2, and from wks01 I managed ansible2 from a web gui. With cockpit, I can send commands to ansible2 via a terminal on cockpit. Next I added ansible2 to my emily.local domain, as well as adding the domain admins from emily.local to the sudo group of ansible2, Finally I installed cockpit on ansible1 and then managed both machines from the webgui on cockpit. Everything about cockpit is in this article [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/cockpit).  
  
## Articles for this week

- [secure ssh on centos8](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/secure-ssh)
- [nmcli](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/nmcli)
- [cockpit](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/cockpit)





## Reflections and troubleshooting.

For this lab it was fairly straightforward and didn't take too much time to complete, although I did have a few bumps. The first issue was when I was changing the ip address, if I restarted Network Manager it wouldn't always update the ip address. I found that I could also use the command:    
```
nmcli con up ens192
```
The other major trouble spot was when I editing the sudoers file, I messed up the syntax and I broke the file, and couldn't edit the file with any named admin account. Luckily, I had the password to the root account and was able to open the file and fix my mistake. Although before I realized I could edit the file as the root user, I researched ways to fix a sudoers file. Several websites mentioned editing the file with visudo, instead of using vi or nano, as it seemed if you didn't have root access, then there wasn't to much that could be done to fix the file.

## Research

**sudoers file**: The sudoers file is located at `/etc/sudoers` by default. While it is possible to edit the file with something nano or vi it is recommended to edit the file with `visudo`. The visudo command will open a normal text editor, although it will validate the syntax of the sudoers file when saved. This is important as a broken sudoers file can break the entire machine and make it impossible for any user besides root to obtain elevated privileges. On centos machines, the visudo editor is configured to use vi, while on ubuntu machines it is configured to use nano. To edit a file with visudo the syntax is 

```
visudo -f /etc/sudoers.d/ssy265
```
In the file, users, groups, and aliases can be defined and can be configured to have/have not different permissions (_[Ellingwood](https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file)_).  

**NetworkManager**: it is a daemon which can detect and configure the networks for systems. Network manager can be used wired or wireless networks. NetworkManager was originally developed by RedHat, but it is currently being hosted by the GNOME project (_[NetworkManager - ArchWiki](https://wiki.archlinux.org/index.php/NetworkManager)_). NetworkManager using dispatcher scripts which are located in the `/etc/NetworkManager/dispatcher.d` directory. Every script needs two inputs which are the interface name of the connection as well as the action to be performed. It is also possible to configure a VPN with NetworkManager, fairly easily as well as activate or deactivate a VPN connection 
(_[NetworkManager: NetworkManager Reference](https://developer.gnome.org/NetworkManager/stable/NetworkManager.html)_).   

**SELinux:** or Security-Enhanced Linux is a security architecture for Linux systems. It allows the administrators to control user access easier and was originally developed by the NSA. In SELinux there are defined access controls for all applications, processes, and file on a system. There are rules that tell SELinux what can or can't be accessed. So an application or process would make a request to access something like a file. Then the SELinux checks with something called the access vector cache, which stores permissions for the subjects and objects. If SELinux doesn't have enough information in the cache it will send a request to the security server. The security server will then check the security context for the app or process and the file which is trying to be accessed. The security context is taken from the SELinux policy database, and permission is either granted or denied( _[What Is SELinux?](https://www.redhat.com/en/topics/linux/what-is-selinux#:~:text=Security%2DEnhanced%20Linux%20(SELinux),Linux%20Security%20Modules%20(LSM).)_ ).  

***

Sources:

Ellingwood, Justin. “How To Edit the Sudoers File.” _DigitalOcean_, 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://www.digitalocean.com/community/tutorials/how-to-edit-the-sudoers-file. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Accessed 25 Mar. 2021.

_NetworkManager - ArchWiki_. https://wiki.archlinux.org/index.php/NetworkManager. Accessed 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 24 Mar. 2021.

_NetworkManager: NetworkManager Reference Manual._

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; https://developer.gnome.org/NetworkManager/stable/NetworkManager.html. Accessed 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 24 Mar. 2021.

What Is SELinux? https://www.redhat.com/en/topics/linux/what-is-selinux. Accessed 24 Mar. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2021

***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-7">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-9 "> next ➡️  </a>
</p>

