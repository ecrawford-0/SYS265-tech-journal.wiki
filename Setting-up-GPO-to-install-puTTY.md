# Setting up GPO to install puTTY

## Machines used
| hostname  | ip address and submask | gateway  |    dns  server | search domain  |
| --------- |  ---------   | -------- | -------- | ----------------   | 
| mgmt01-emily|  10.0.5.10/24 | 10.0.5.2 | 10.0.5.5 | emily.local              |
| wks01-emily|  10.0.5.150/24 | 10.0.5.2 | 10.0.5.5| emily.local| 

On mgmt01 first I installed putty, then I moved the application to the network share. Next, I installed Group Management. On the interface I created a new GPO under Software Deploy.

![tech-journal-create-GPO](https://user-images.githubusercontent.com/61421800/114646170-c3e5fb00-9ca8-11eb-8267-fe1179583f01.PNG)

Next I edited the GPO, under Computer Configuration -> Policies -> Software Settings -> Software Installation, and added the putty package from the file share. 

![tech-journal-GPO-install-putty](https://user-images.githubusercontent.com/61421800/114646361-1de6c080-9ca9-11eb-9b7e-31f7320d5308.PNG)

After the GPO was setup on wks01 I logged in and ran the command 
```
gpupdate /force
```
Then I restarted the machine, and now putty is installed on the machine. 

![tech-journa;-wks01-putty](https://user-images.githubusercontent.com/61421800/114653504-314c5880-9cb6-11eb-97e2-476c6869e99c.PNG)