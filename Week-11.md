# Week 11 AD Group Policy and SW Deployment
For this week's lab I setup a GPO and deployed puTTy. I also created, moved, and deleted OUs with powershell commands.

## Machines used in lab:
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| mgmt01-emily|  10.0.5.10/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |
| ad01-emily|  10.0.5.5/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |
| wks01-emily|  10.0.5.150/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |


## Steps taken in lab

On mgmt01, I created an OU called test OU, then I created a OU called Software Deploy with powershell. After I moved wks01 and my domain user account into the OU. Then I deleted the test OU with powershell.  To read of the process of everything stated above, read [this](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Creating,-deleting,-and-moving-OUs-and-items-with-gui-and-powershell) article I made. After I  setup a file share on mgmt01 called Software, documentation [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Creating-a-file-share). Next step was deploying and installing the putty to other devices via a GPO to see documentation, read article [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Setting-up-GPO-to-install-puTTY). Lastly, I checked the event viewer logs  I then checked with the event log on the windows event log as well as using powershell to look through the events. See article [here](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Searching-the-Event-Log-with-gui-and-powershell) on more documentation.   

## Articles for this week

- [Creating, deleting, and moving OUs and items with gui and powershell](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Creating,-deleting,-and-moving-OUs-and-items-with-gui-and-powershell)
- [Creating a file share](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Creating-a-file-share)
- [Setting up GPO to install puTTY](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Setting-up-GPO-to-install-puTTY)
- [Searching the Event Log with gui and powershell](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Searching-the-Event-Log-with-gui-and-powershell)  

## Reflections and troubleshooting.


<p align="left">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-9">⬅️  previous </a>
</p>

<p align="right">
    <a href="https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-12 "> next ➡️  </a>
</p>

