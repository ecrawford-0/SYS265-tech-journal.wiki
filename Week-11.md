# Week 11 AD Group Policy and SW Deployment
For this week's lab I setup a GPO and deployed puTTy. I also created, moved, and deleted OUs with powershell commands.

## Machines used in lab:
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| mgmt01-emily|  10.0.5.10/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |
| wks01-emily|  10.0.5.150/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |


## Steps taken in lab
The first step was to prepare to a new test OU. For this part, Is simply used to gui and on mgmt01, right-clicked ad01 and select Active Users and Computers. Under the domain, right-click and select new, finally select Organizational Unit.

![tech-journal-0](https://user-images.githubusercontent.com/61421800/114643552-e0cbff80-9ca3-11eb-9375-189fbbba2349.PNG)


Give the OU a name, also notice that by default the organization unit is protected from accidental deletion. This will prevent the OU from being deleted, so if the OU will only exist for a limited time, then uncheck the box. If the OU is very important, then leave it so it can't be accidently deleted.

![tech-journal-01](https://user-images.githubusercontent.com/61421800/114643663-1d97f680-9ca4-11eb-9fa0-9a8f4d31532d.PNG)

While using the gui in windows is very nice as it is easy to understand, it can be a little slow and so I used a powershell to automate the process of creating OUs. Next I Moved wks01 and a domain user to a new OU I created on powershell. Finally I deleted the Test OU I originally created with the gui.   To read of the process of everything stated above, read [this]() article I made.

After I  setup a file share on mgmt01.To do this I installed the `File server` and `File Server Resource Manager` server roles as well as the `File Server Resource Manager Tools` features. Then I created a Share on mgmt01 called Software and placed putty onto the share.

![tech-journal-shares](https://user-images.githubusercontent.com/61421800/114645589-c09e3f80-9ca7-11eb-9c08-56c07ad8df73.PNG)

Next is step was deploying and installing the software to other devices via a GPO. On mgmt01 I installed Group Management. On the interface I created a new GPO under Software Deploy.

![tech-journal-create-GPO](https://user-images.githubusercontent.com/61421800/114646170-c3e5fb00-9ca8-11eb-8267-fe1179583f01.PNG)

Next I edited the GPO, under Computer Configuration -> Policies -> Software Settings -> Software Installation, and added the putty package from the file share. 

![tech-journal-GPO-install-putty](https://user-images.githubusercontent.com/61421800/114646361-1de6c080-9ca9-11eb-9b7e-31f7320d5308.PNG)

After the GPO was setup on wks01 I logged in and ran the command 
```
gpupdate /force
```
Then I restarted the machine, and now putty is installed on the machine. I then checked with the event log on the windows event log as well as using powershell to look through the events. See article [here]() on more documentaiton.   

## Articles for this week

- [Creating, deleting, and moving OUs and items with gui and powershell]()
- [Creating a file share]()
- [Setting up GPO to install puTTY]()
- [Searching the Event Log with gui and powershell]()  

## Reflections and troubleshooting.



<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-9">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-12 "> next ➡️  </a>
</p>

