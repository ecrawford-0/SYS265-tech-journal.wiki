# Lab Summary
For this week's lab I setup Git on docker01, web01, and mgmt01. Git is an open source software with version control capabilities, and for this lab I used to it more for syncing files across the different systems. The other half of the lab consisted of securing ssh by creating users which signed in with a private key instead of using a password.

## machines used in lab:
| hostname  | 
| --------- |  
|docker01-emily| 
|mgmt01-emily |
|web01-emily |


## Steps taken in lab
First I installed git onto all the machines used for the lab, then I cloned my repository to each of the machines. I then added files from each of the machines. Next I hardened ssh by creating my script and uploaded it to by github page, where I could easily download the file to my local machines and run the script to hardened ssh on that particular machine.
 
### Step 1. Install git 
On web01, to install git use the command `sudo yum install git` .
On docker01, git should be installed by default but if it isn't there, run the command `sudo apt install git`.
On Windows go to the page: https://git-scm.com/download/win, it should start downloading automatically, but if not select the 64-bit installer.
 

## useful git commands
`git add`

`git commit -m "enter your comment here"`

`git push` 

`git pull`

`git status`

***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-5">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-7 "> next ➡️  </a>
</p>



this week the upstream gateway (10.0.17.2) was down, so I recreated the necessary machines on my local machine.
I used 

`ssh-keygen -b 2048 -t rsa -f /tmp/sshkey -q -N ""`
http://www.linuxproblem.org/art_9.html
https://kennethghartman.com/change-config-settings-using-a-bash-script/
