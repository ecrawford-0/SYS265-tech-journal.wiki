# Lab Summary


In this week's the focus was on automating the process of downloading services and software using ansible. For this lab, the machines nmon01, web01, and docker01 were retired and three new machines were added called controller-emily, ansible1-emily, and ansible2-emily. Controller was used to control ansible1, ansbile2, as well mgmt01 and wks01. 


## New Machine setup:
| hostname  | ip address and submask | gateway  |    dns  server | search domains  | OS |
| --------- |  ---------   | -------- | -------- | ----------------   | ----------- | 
| controller-emily|  10.0.5.90/24 | 10.0.5.2 | 10.0.5.5 | emily.local              | ubuntu |
| ansible1-emily|  10.0.5.91/24 | 10.0.5.2 | 10.0.5.5 | emily.local              | centOS7  | 
| ansible2-emily|  10.0.5.92/24 | 10.0.5.2 | 10.0.5.5 | emily.local              | centOS8 |

## Links to config files used for lab:
| file name including path  | device | description   | 
| --------- |  ---------   | -------- | 
| [/etc/hosts](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/hosts)| controller  | this is the hosts file, I changed the second line of the file to reflect my hostname controller-emily | 
| [/etc/cloud/cloud.cfg](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/cloud.cfg)| controller  | this file I changed so that the new hostname would be preserved |  
|[/etc/netplan/00-installer-config.yaml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/00-installer-config.yaml) | controller  | This file is used to configure the networking for controller |  
|[etc/sudoers.d/sys265](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/ansible1/sys265) | ansible1 and ansible 2   | In this file I added a rule that would allow the user deployer to use the sudo command without entering a password |  
|[/home/deployer/ansible/inventory.txt](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/inventory.txt) | controller   | This file is used by ansible and identifies the hosts which ansible can run commands to as well as what group the hosts are part of |  
| [/home/deployer/ansible/roles/webmin.yml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/roles/webmin.yml) | controller   | This is the ansible playbook file to install webmin on ansible2 |  
|[/home/deployer/ansible/roles/nextcloud.yml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/roles/nextcloud.yml) | controller  | This is the ansible playbook to install and configure nextcloud on ansible1  |  
| [/var/www/nextcloud/config/config.php](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/ansible1/config.php)| ansible1   | This is the config file for nextcloud, I had to add ansible1-emily as a trusted domain |  
| [/home/deployer/ansible/ansible.cfg](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/ansible.cfg)| controller  | This file is the config file for ansible and I changed the file to disable host key checking |  
| [/home/deployer/ansible/roles/windows_software.yml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/roles/windows_software.yml)| controller  | This is the ansible playbook to install several windows application to mgmt01 and wks01  |  


## Steps taken in lab

### Step 1. Setting up new machines 
For this first step, I had to set the hostname from the default value, set static ips for all machines, create named sudo accounts, as well as updating my dns records to include my new machines. First I configured my ubuntu machine. I logged in and created 2 accounts one called `emily` and the other called `deployer`. I used the command `sudo adduser emily` and `sudo adduser deployer`, then I added both accounts to the sudo group with the commands `sudo usermod -aG sudo emily` and `sudo usermod -aG sudo deployer`. Next I changed the hostname from the default value to `contoller-emily`. I edited the  hosts file located at [/etc/hosts](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/hosts) so it looks like the following screenshot

![tech-journal-1](https://user-images.githubusercontent.com/61421800/111329424-80668580-8645-11eb-9f9b-01cbcb047ea4.PNG)

Next I changed the file located at [/etc/cloud/cloud.cfg](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/cloud.cfg) so that the hostname will be preserved and the file will look like the following:

![tech-journal-2](https://user-images.githubusercontent.com/61421800/111331968-c7557a80-8647-11eb-8086-4b3ced81dce1.PNG)

Finally I ran command `hostnamectl set-hostname controller-emily`. Then I logged out and logged back into the machine and the new hostname was applied. Next to configure the networking, I simply reused the 00-installer-config.yml file I uploaded to my git repo, so I downloaded the file modified the file so it looks like the screenshot below, and placed the file in the location [/etc/netplan/00-installer-config.yaml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/00-installer-config.yaml)  then to apply the changes I ran the command `sudo netplan apply`

![tech-journal-3](https://user-images.githubusercontent.com/61421800/111333233-e1438d00-8648-11eb-95ce-831c352e5a09.PNG)

Next I moved on to configuring ansible1. I added a sudo user called deployer with the command `sudo useradd deployer`, then I added them to the wheel group with the command `sudo usermod -aG wheel deployer`. Next to change the network settings and hostname I used nmtui and set the ip address, gateway, dns server, search domain, and hostname so it reflects the [table](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-7#new-machine-setup) above. To apply the changes I ran the command `sudo systemctl restart network`

Next I configured ansible2, the process was very similar to setting up on ansible1, except for a few changes. I added a new user called deployer with the  command `useradd deployer`, then I added them to the wheel group with the command `usermod -aG wheel deployer`. Then I used nmtui and changed the network settings and set the hostname to reflect the [table](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-7#new-machine-setup) above. To apply the network changes I ran the command `sudo nmcli connection down ens192 && sudo nmcli connection up ens192`. To apply the hostname changes, I simply logged out and logged back in. 

Finally I added DNS records for ansible1, ansible2, and deployer via mgmt01. 

![tech-journal-4](https://user-images.githubusercontent.com/61421800/111335994-37b1cb00-864b-11eb-9561-69715469285f.PNG)


### Part 2. Install ansible and setup passwordless ssh using RSA keys
Now all the machines are properly setup and networked, ansible can be installed on controller with the command `sudo apt install ansible`. Next I created a file at [/etc/sudoers.d/sys265](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/ansible1/sys265) on both ansible1, and ansible2 so that when using a sudo command as deployer, it won't ask to enter deployer's password. 

![tech-journal-5](https://user-images.githubusercontent.com/61421800/111338004-f4585c00-864c-11eb-9bd8-eae81bb3bde2.PNG)

Next to allow controller to ssh to ansible1 and ansible2, I first have to create a public and private RSA key pair. On controller I created an RSA keypair with the command `ssh-geygen -t rsa`, and I created a passphrase for the key

![deployer-generate-rsa-password](https://user-images.githubusercontent.com/61421800/111338749-8fe9cc80-864d-11eb-971c-4e3f437b175f.PNG)

Next I copied the public key to both machines using the command `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@ansible1-emily` and `ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@ansible2-emily` 

![copy rsa-key](https://user-images.githubusercontent.com/61421800/111339170-eeaf4600-864d-11eb-9e9d-177c7ee52ba2.PNG)

Now I could ssh to deployer@ansible1 or deployer@ansible2 using the rsa passphrase instead of deployer's password, but to ssh without even entering the rsa passphrase I used ssh-agent, which can decrypt my private key for several hours. First on controller I would run the command `eval $(ssh-agent)` the output will be Agent pid followed by the pid, which will change. Then run the command `ssh-add -t 14400` the command will ask for the rsa passphrase, and will allow me to ssh into deployer@ansible1 or deployer@ansible2 without entering the passphrase for 4 hours. 

![tech-journal-6](https://user-images.githubusercontent.com/61421800/111341088-924d2600-864f-11eb-8334-ae4677e2480d.PNG) 

### Part 3. Running commands on multiple systems with ansible
Now ansible can be used to push out a single command to multiple computers, but first I created an ansible folder, and inside the folder, a file called inventory.txt, finally I created folder called roles which is empty. In the inventory file I added the ansible1-emily and ansible2-emily, so the file looks like the screenshot below  

Then I ran some commands using ansible to push any simple command such as  id or uptime to both ansible1 and ansible2. The syntax is as follows `ansible [the hosts to run the command on, can be the value 'all' or a designated group -a [the command to run] inventory.txt` Besides running ansible on all the hosts in the inventory file, groups can be designated in the inventory file and when running the ansible command, a group can designated and commands will only be run on the hosts apart of a certain group. The screenshot below first shows the commands id and uptime being run on ansible1 and ansible2, as they are all the hosts designated in the inventory.txt file. Then I edit the inventory.txt file and create a group called webmin and then add ansible2 to the group. When I run ansible command, it runs the command id and uptime to ansible2 only. 
 
![tech-journal-7](https://user-images.githubusercontent.com/61421800/111400136-11b51680-869d-11eb-8b19-a006cb03ad75.PNG)

### Part 4. Installing custom roles using Ansible-galaxy 

Besides just running simple commands like ping or id, ansible can be used to perform more complex actions like downloading and configuring a new service using ansible roles. For this lab I downloaded ansible roles other users created on ansible galaxy. The first role I installed was webmin, which is a    
web-based monitoring tool. I used the command `ansible-galaxy install seuadmin.webmin -p roles/` the -p roles/ indicates the location of where the role will be installed. Now that I installed the role, I have to create a ansible playbook, I named mine webmin.yml and it is located in [/home/deployer/ansible/roles](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/roles/webmin.yml)

![tech-journal-8](https://user-images.githubusercontent.com/61421800/111401107-0a8f0800-869f-11eb-9a52-555079351d32.PNG)

Next I ran the ansible playbook with the command `ansible-playbook -i inventory.txt roles/webmin.yml`, the service webmin will be installed and configured, and then I can view the webmin system information via the web interface. 

![6](https://user-images.githubusercontent.com/61421800/111402009-c866c600-86a0-11eb-9d9c-640fdef0997f.PNG)

I also installed a role from the user rbicker to install and configure a service called nextcloud on ansible1. First I installed the service from ansible-galaxy with the command `ansible-galaxy install rbicker.nextcloud -p roles/`. Next I created the playbook file called nextcloud.yml located at [/home/ansible/roles/](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/roles/nextcloud.yml) 

![tech-journal-9](https://user-images.githubusercontent.com/61421800/111402983-922a4600-86a2-11eb-8432-26b05efcced8.PNG)

Next I edited the inventory file so that ansible1 was part of a group called nextcloud, and I left ansible2 as part of the webmin group. Then I ran the playbook with the command `ansible-playbook -i inventory.txt roles/nextcloud.yml`. This role had many tasks to complete, but after all 63 tasks were completed I could use the nextcloud service. Although there were two actions I needed to perform which were not apart of the tasks ran in the playbook. The first was I needed to open the firewall on port 443 on ansible1 by running the command `sudo firewall-cmd --add-port=443/tcp --permanent`, then reloaded the firewall with the command `sudo firewall-cmd --reload`.  Next I had to slightly edit the trusted hosts setting in the configuration file located at [/var/www/nextcloud/config/config.php](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/ansible1/config.php). After I restarted the nginx service, which nextcloud runs on with the command `sudo systemctl restart nginx`


![tech-journal-next-cloud-config](https://user-images.githubusercontent.com/61421800/111404451-29909880-86a5-11eb-8850-dc848c088cd5.PNG)

### Part 5. Ansible on Windows 

While I have been using ansible to push commands to linux machines, ansible is also compatible with windows. To prepare mgmt01 for ansible, I made sure OpenSSH was running, and then I set Powershell to be the default shell for SSH by running the commands in a powershell terminal on mgmt01 `Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true` followed by the command `New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`. Now I could ssh from controller to mgmt01 using my named adm account by using the command `ssh emily.crawford-adm@emily.local@mgmt01-emily`. I then updated my inventory.txt file and added mgmt01-emily to a group called [windows] and set the ansible variable to be powershell. To test everything is working to this point I ran the command `ansible windows -i inventory.txt -m win_ping -u emily.crawford-adm@emily.local --ask-pass` In the command the `-m win_ping` is running a module for sending a ping for windows devices rather than me specifying some command. The next flag `-u emily.crawford-adm@emily.local` is specifying which user I want to login, finally the `--ask-pass` flag will prompt me to enter the password for emily.crawford-adm to run the module.

![tech-journal-10](https://user-images.githubusercontent.com/61421800/111412663-32886680-86b3-11eb-9749-8d8b7c484010.PNG)

Next I added wks01 as a host in the inventory file, and this is the final time I edited the file and this is the version uploaded to Github [here](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/inventory.txt). Although if I try to run the win_ping module it will fail for wks01 as I have not sshed into wks01 and have not added the host to the list of known hosts. To get around this, I simply created a file called [ansible.cfg](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/ansible.cfg) and set the defaults to not check the host key. Next I tested that I could ping wks01 and mgmt01 from controller using the win_ping module with the command `ansible windows -i inventory.txt -m win_ping -u emily.crawford-adm@emily.local --ask-pass`

![tech-journal-11](https://user-images.githubusercontent.com/61421800/111413809-52b92500-86b5-11eb-9fec-dfe91d207626.PNG)

Now that I now I can push commands to both windows machines from controller, I used win_chocolatey to install some windows applications on both devices from controller. I created a new ansible playbook called [windows_software.yml](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/controller1-emily/ansible/roles/windows_software.yml). The file will download firefox, 7zip, and notepad++. After I ran the playbook with the command `ansible-playbook -i inventory.txt roles/windows_software.yml -u emily.crawford-adm@emily.local --ask-pass`

![tech-journal-12](https://user-images.githubusercontent.com/61421800/111414563-93fe0480-86b6-11eb-906a-c395e63b382a.PNG)

***
<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-6">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-8 "> next ➡️  </a>
</p>

