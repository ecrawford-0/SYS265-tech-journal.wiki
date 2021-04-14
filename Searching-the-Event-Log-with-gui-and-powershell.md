# Searching the Event Log with gui and powershell

## Machines used:
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| wks01-emily|  10.0.5.150/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |

 PuTTy was installed with the group policy on wks01, but to verify, I checked the logs in the Event Viewer. Under the System Windows Logs. I used the Find feature on the right hand side to search for the word "puTTy", to find relevant logs, and the first one was a log of putty being successfully installed via the GPO. Also make note of the event ID number.

![event-view-full](https://user-images.githubusercontent.com/61421800/114654043-4e355b80-9cb7-11eb-81ec-54bbc9be19f5.PNG)

To search for a specific log on powershell I used the command

```
Get-EventLog -Logname System InstanceID [enter event ID from the event viewer]
```

![3b](https://user-images.githubusercontent.com/61421800/114654075-60af9500-9cb7-11eb-995b-8c0d69d5203e.PNG)