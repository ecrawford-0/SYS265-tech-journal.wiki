# Week 8 Centos 8
For this week's lab it was relatively light, and I looked at some of Centos8's features including cockpit and using nmcli more. I also joined ansible2 to my emily.local domain and managed ansible1 from ansible2 over cockpit.

## New Machine setup:
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| ansible2-emily|  10.0.5.**234**/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |


## Steps taken in lab

The first step I took in the lab, was to secure ssh, by disabling the capability for someone to login via ssh with the root user on ansible2. To read more about securing ssh on centos machines read the article I made this week [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/secure-ssh). After ssh was secured, I changed the ip address from 10.0.5.92 to 10.0.5.234, to read more about nmcli I made an article this week [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/nmcli). Finally I setup cockpit on ansible2, and from wks01 I managed ansible2 from a web gui. I was able to send commands to ansible2 via a terminal on cockpit. To setup cockpit I wrote an article here. After cockpit was setup for ansible2, I added ansible2 to my emily.local domain, and documented the process here. Next I added the domain admins from emily.local to the sudo group, I wrote the documentation [here](). Finally I installed cockpit on ansible1 and then managed both machines from the webgui on cockpit, and wrote the article [here]().  

cockpit, and even manage ansible1 with cockpit as well. To read more about cockpit read my article I made this week [here]()
  
## Articles for this week

- [secure ssh on centos8](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/secure-ssh)
- [nmcli](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/nmcli)
- [cockpit](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-8/cockpit)
- [join centos8 to domain with cockpit]()
- [make domain admins sudo users on centos]()
- [manage ansible1 with cockpit]()





## reflections and troubleshooting.

For this lab it was fairly straightforward and didn't take too much time to complete, although I did have a few bumps. The first issue was when I was changing the ip address, if I restarted Network Manager it wouldn't always update the ip address. I found that I could also use the command:    
```
nmcli con up ens192
```
The other major trouble spot was when I editing the sudoers file, I messed up the syntax and I broke the file, and couldn't edit the file with any named admin account. Luckily, I had the password to the root account and was able to open the file and fix my mistake. Although before I realized I could edit the file as the root user, I researched ways to fix a sudoers file. Several websites mentioned editing the file with visudo, instead of using vi or nano, as it seemed if you didn't have root access, then there wasn't to much that could be done to fix the file.

## research

 

