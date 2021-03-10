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
 
### Part 1. Installing and using git
The process to install git on linux based machines is quite simple as only a single command needs to be ran. On web01, to install git use the command `sudo yum install git` .
On docker01, git should be installed by default but if it isn't there, run the command `sudo apt install git`.
On Windows go to the page: https://git-scm.com/download/win, it should start downloading the git installer automatically, but if not select the 64-bit installer. Next run the the installer and leave everything as the default values. 
 
Now that git has been installed on all the devices I can clone my repository to each machine with the command `git clone https://github.com/ecrawford-0/SYS265-tech-journal` This will essentially download my entire techjournal repository and everything included. To download a different repository simply change the url to the desired git repo. After the repo is cloned to the local machine, it can be navigated to and you can view all the contents of the repo. In the screenshot below shows the process of downloading my repo and then navigating to the repo.

![tech-journal1](https://user-images.githubusercontent.com/61421800/110561821-5e857400-8116-11eb-8994-4db55a7fe9ee.PNG)

Besides downloading the repo, I also uploaded files from my local machines to the repo as well. To do so first copy the desired file from the local machine to the local repo. So if on mgmt01, I wanted to upload a file from my downloads to called `uploaded_from_mgmt01.txt` to my repo I had to first move the file into the `SYS265-tech-journal repo directory`.   

![tech-journal2](https://user-images.githubusercontent.com/61421800/110562513-a0fb8080-8117-11eb-960e-e96b16b5fb47.PNG)

Now to upload the file I have to add the files, commit those files, then finally push those files to my repo. To add a specific file use the command `git add [the file path]`, or alternatively to upload all new files added the repository use the command `git add .` I then always check the status of which files are ready to be committed with the command `git status`. In the screenshot below I only added `uploaded_from_mgmt01.txt` to be committed, but I also added another file called `buff orp.png` to the repository, but I didn't add it, so it will not be committed. 
 
![tech-journal4](https://user-images.githubusercontent.com/61421800/110563089-bde48380-8118-11eb-93bc-94079d149af3.PNG)

Before committing the changes, since this was the first time I'm committing, I need to setup the email and username to be the email and username which I used to create my github account. I used the command `git config user.name ecrawford-0` and `git config user.email emily.crawford@mymail.champlain.edu`. Now I can finally commit the changes by using the command `git commit -m "this is where you enter a message about the commit"`. The last step is the push the changes with the command `git push`, you will be asked to provide your github credentials, and if everything goes right the file will be uploaded to the git repository and it can be viewed from github.

![tech-journal5](https://user-images.githubusercontent.com/61421800/110564263-8aa2f400-811a-11eb-979d-299b8e87541e.PNG)

![tech-journal6](https://user-images.githubusercontent.com/61421800/110564260-88409a00-811a-11eb-8697-aa7374ae641f.PNG)

Although on web01 and docker01, the new file is not automatically synced with the remote repo, to update the local repo with the new file, I have to pull the remote repo down with the command `git pull`. The screenshot below shows on web01, I did not have the file `uploaded_from_mgmt01.txt` on my local repository, so I used the command `git pull` and downloaded the file so now the local repo on web01 was up to date. 

![tech-journal7](https://user-images.githubusercontent.com/61421800/110564837-82978400-811b-11eb-941b-4bfa4eb777cf.PNG)

To summarize these are the steps for working with git
1. install git on machine
2. clone the repository with `git clone`
3. modify files in local repo, and then make sure to add them with `git add` 
4. configure the `user.name` and `user.email` if this is the first time making a commit on the machine 
5. commit the files using command `git commit -m "message"`
6. finally push the files to the remote repo with the command `git push`

### useful git commands
`git add` : add the files which are going to be committed

`git commit -m "enter your comment here"`: commit the added files

`git push` : after commiting, push the changes to the remote repo

`git pull`  : pull down the remote repo 

`git status` : check the status of any files added or not added


## Part 2: securing SSH
For the second part of the lab I secured ssh by creating users which can only login via rsa key. I first generated the public and private key on web01 using the command `ssh-keygen -t rsa -C "sys265"`. Two keys are created a public key and a private key, the public key was called `id_rsa.pub` and the private key was called `id_rsa`. The private key is to stay on web01 and never be moved, or uploaded to the internet. The public key is meant for the public to access it, and I uploaded it to my github repo in the directory `SYS265-tech-journal/linux/public-keys/`. 

On docker01 I manually created a new user called sys265 as well as a home directory and .ssh folder with the command `sudo useradd -m -d /home/sys265 -s/bin/bash sys265` and `sudo mkdir /home/sys265/.ssh`. After the user had the directories I downloaded the public key from my remote repo and placed them in the user's .ssh folder using the command `sudo cp SYS265-tech-journal/linux/id_rsa.pub /home/sys265/.ssh/authorized_keys`. Now the key is downloaded although I can't ssh with this user yet, as I have the change the permissions a little. First I changed the permissions of the /home/sys265/.ssh file so only the user can read, write, and execute with the command `sudo chmod 700 /home/sys265/.ssh`. Next I changed the public key file, called `auhthorized_keys` so that the owner can only read and write the file with the command `sudo chmod 600 /home/sys265/auhtorized_keys`. Finally I changed the owner and group of the /home/sys265/.ssh and everything else inside, from root to the sys265 user with the command `sudo chown -R sys265:sys265 /home/sys265/.ssh`

![tech-journal8](https://user-images.githubusercontent.com/61421800/110567808-153a2200-8120-11eb-92c8-215e140d94cd.PNG)

Now I can ssh in with the user sys265 from web01 to docker01 and I don't have to use a password since when I ssh in, I use the private key on web01 and it checks with the public key on docker01 and as the public and private key are mathematically related, it does some calculations and lets me login. I also created a script that creates a user that can ssh into web01 using public/private keys [here](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/linux/centos7/secure-ssh.sh). In the script I also edit the ssh config file to change it allow root to login over ssh using the command 
`sudo sed 's/#\?\(PermitRootLogin\s*\).*$/\1 no/' /etc/ssh/sshd_config > temp.txt` and `sudo mv -f temp.txt /etc/ssh/sshd_config`.

**_MAYBE DELETE this_** I also created another script for the server to generate the rsa keys and upload them to git as well, you can find that [here]()

### to summarize how I used keys 
1. generate key on server
2. upload the public key from server to remote repo
3. on client computer create a new user, and add the public key of the server from the remote repo
4. ssh from client computer with new user using public key to connect to server 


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
