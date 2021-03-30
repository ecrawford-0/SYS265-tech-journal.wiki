# Creating File shares on a windows server core machines 

## Machines used

| hostname  | ip address and submask | 
| --------- |  ---------   | 
| dfs1-emily|  10.0.5.13/24 |
| mgmt01-emily|  10.0.5.10/24 |
| dfs2-emily|  10.0.5.14/24 |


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

