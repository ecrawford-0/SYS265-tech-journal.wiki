# Week 9 - File Services  
For this week's lab I setup DFS as well as creating two shared folders on two new machines which can be accessed by anyone of the network.

## new machine setup
| hostname  | ip address and submask | gateway  |   prefered dns  server | domain
| --------- |  ---------   | -------- | -------- | ---- |
| dfs1-emily|  10.0.5.13/24 | 10.0.5.2 | 10.0.5.5 | emily.local |
| dfs2-emily|  10.0.5.14/24 | 10.0.5.2 | 10.0.5.5 | emily.local |

## Steps taken in the lab

For this lab I had to setup two new windows server core machine. I had to network both the machines by setting the ip address, subnet mask, default gateway as well as the prefered dns server using `sconfig`. After I joined  both the machines to my `emily.local` domain. After I entered the username and password for one of my domain admins, I had the option to rename the computer, and I changed the names for both machines. Next I first created 2 file shares on two different machines, I wrote an article [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Create-File-Share). Then I setup DFS and all the components needed for it to function properly, I wrote an article [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/setup-DFS). 

## Articles this week:
- [create file share](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Create-File-Share)
- [setup DFS](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/setup-DFS)

***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-8">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-10"> next ➡️  </a>
</p>

