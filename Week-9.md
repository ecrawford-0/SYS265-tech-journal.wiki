# Week 9: File Services  
- 2 new Server 2019 machines added called DFS1 and DFS2
- I had to cable the new machines, properly network them, join them to my domain, and 

- After logging in, changed admin password, then used sconfig, to change the ip address and. I then set the hostname to dfs1-emily and dfs2-emily. A1

To do all of this with one reset
- set ip address, subnet, gateway,  
- then join domain, enter emily.local as domain name, and I used my emily.crawford-adm  account
- it will prompt to change hostname, change the hostname and then restart the machine. Now when logging back in, I can login with my domain accounts. 

![techjournal1](https://user-images.githubusercontent.com/61421800/112563629-19b53a80-8db0-11eb-952f-cf24d5411a86.PNG)



| hostname  | ip address and submask | gateway  |   prefered dns  server | 
| --------- |  ---------   | -------- | -------- | 
| dfs1-emily|  10.0.5.13/24 | 10.0.5.2 | 10.0.5.5 |
| dfs2-emily|  10.0.5.14/24 | 10.0.5.2 | 10.0.5.5 |


Now back on mgmt01, add dfs1 and dfs2, by clicking Manage -> Add servers. After the servers are added it will look the screenshot below:

![mgmt01-servers](https://user-images.githubusercontent.com/61421800/112563435-b6c3a380-8daf-11eb-9fa1-a9e33b35a0e4.PNG)

On dfs1, right click and add select "Add Roles and Features". Then where it says server roles select "File Server". Don't add any features and finish the installation.

![techjournal-2](https://user-images.githubusercontent.com/61421800/112563605-0f933c00-8db0-11eb-9727-564ddf4bb62f.PNG)

Repeat the same steps for dfs2. Then right click "computer management" on dfs1, go to Shared Folders, and go to shares. Right click and "Create new share". This will bring up a wizard. For the share location on dfs1 I set it as `C:\dfs1`. 

![techjournal-3](https://user-images.githubusercontent.com/61421800/112563790-6ac52e80-8db0-11eb-909d-118c22f4640a.PNG)

Then on the page for permissions, set it so that Administrators have full access and other users only have read access. 

![techjournal-3-5](https://user-images.githubusercontent.com/61421800/112563817-76b0f080-8db0-11eb-8094-77f67e0be4a2.PNG)

When the share is created it will look like the screenshot below.

![techjournal-4](https://user-images.githubusercontent.com/61421800/112563895-9a743680-8db0-11eb-8edc-94388353eb69.PNG)

Now on mgmt01 install the DFS Namespace and DFS Replication server roles for file and storage service and install DFS Management Tools feature as a Remote Server Admin tool for file services. 

![techjournal-5](https://user-images.githubusercontent.com/61421800/112564460-add3d180-8db1-11eb-9af6-121f71bdd991.PNG)

Go back to dfs1 and dfs2 and install the DFS Replication server role. 

![techjournal-6](https://user-images.githubusercontent.com/61421800/112564625-fd1a0200-8db1-11eb-98fc-2937f2e6ebef.PNG)

Next I created a DFS namespace on mgmt01. 

![techjournal-7](https://user-images.githubusercontent.com/61421800/112565447-723a0700-8db3-11eb-8eec-f1e45bc9df36.PNG)

![techjournal-8](https://user-images.githubusercontent.com/61421800/112565448-723a0700-8db3-11eb-806e-b947f79df457.PNG)

![techjournal-9](https://user-images.githubusercontent.com/61421800/112565449-72d29d80-8db3-11eb-9ae1-e745a1c3566a.PNG)

