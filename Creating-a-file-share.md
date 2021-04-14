# Creating a file share 

## Machines used:
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| mgmt01-emily|  10.0.5.10/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |

To install a file share on mgmt01, I installed the `File server` and `File Server Resource Manager` server roles as well as the `File Server Resource Manager Tools` features. 

![tech-journal-mgmt01-features](https://user-images.githubusercontent.com/61421800/114652925-e0883000-9cb4-11eb-9225-7b309776a98b.PNG)
![tech-journal-mgmt01-server-roles](https://user-images.githubusercontent.com/61421800/114652927-e120c680-9cb4-11eb-9922-9680a712c62b.PNG)

Then I created a Share on mgmt01 called Software 

![tech-journal-shares](https://user-images.githubusercontent.com/61421800/114645589-c09e3f80-9ca7-11eb-9c08-56c07ad8df73.PNG)