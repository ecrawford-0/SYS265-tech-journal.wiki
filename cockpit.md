# Cockpit

## machines used with cockpit
| hostname  | ip address and submask | purpose
| --------- |  ---------   | ------- | 
| ansible2-emily|  10.0.5.234/24 | main machine which was managed with cockpit | 
| ansible1-emily|  10.0.5.91/24 | another machine which was managed with cockpit | 
| wks01-emily|  10.0.5.150 | machine used to manage ansible2 and ansible1 with the webgui| 

## Installation for centos7 and centos8

If the cockpit package and dependencies are not installed on the system yet, run the command 
```
sudo yum install cockpit -y
```
Next enable the service with the command 
```
sudo systemctl enable cockpit
``` 
Start the service with the command
```
sudo systemctl start cockpit
```
Next add cockpit through the firewall with the command 
```
sudo firewall-cmd --add-service=cockpit --permanent
```
Finally reload the firewall with the command 
```sudo firewall-cmd --reload```



First cockpit needs to be installed on ansible2 use the command:
```
sudo systemctl enable --now cockpit.socket
```
Make sure the port 9090 or the cockpit is allowed through the firewall on ansible2. To check to status of the firewall run the command:
```
sudo firewall-cmd --list-all
```
If port 9090 or the service cockpit is not present in the list, add the service/port through with the command
```
sudo firewall-cmd --add-port=9090/tcp --permanent
or
sudo firewall-cmd --add-service=cockpit --permanent
```
Make sure to reload the firewall as well with the command
```
sudo firewall-cmd --reload
```


Next on wks01 navigate to 10.0.5.234:9090. It will show an error because the page is using a self signed certificate and the browser doesn't trust it by default, but at the bottom click proceed anyway. The page after is a login page, use the named admin account and password to login. 
![tech-journal3](https://user-images.githubusercontent.com/61421800/112012680-c87f1f80-8aff-11eb-97d8-82b9efe8cc35.PNG)

With cockpit, it allows for ansible to be controlled with this web gui, there is even a terminal which can be used to run commands similar to how an ssh connection would work. Since I logged in as an admin account I can even run sudo commands and such.

![cockpit-terminal](https://user-images.githubusercontent.com/61421800/112331640-7a992180-8c8f-11eb-94b4-e88cc2d386e1.PNG)

## Join ansible2 to the domain

Besides sending commands to ansible2 with the cockpit terminal, it is possible to join ansible2 to my local emily.local domain with a few clicks instead of typing out a bunch of commands. On the homepage for cockpit on the right hand side, where it says configuration, there is an option for "join domain" 
![tech-journal4](https://user-images.githubusercontent.com/61421800/112012698-ccab3d00-8aff-11eb-9d85-3d1c1fdef278.PNG)

When you click the link, it will bring up a popup menu, enter the domain name as well as a domain admin's username and password.
![tech-journal5](https://user-images.githubusercontent.com/61421800/112023408-98d51500-8b09-11eb-9ba7-aeb0b1d91f08.PNG)

If everything goes well then ansible2 will be joined to the domain and it will show the domain as emily.local instead of join domain.
![tech-journal6](https://user-images.githubusercontent.com/61421800/112023422-9c689c00-8b09-11eb-8aba-2964dd8c6651.PNG)

# Adding domain admin group to sudoer group on ansible

Now that ansible2 is apart of the emily.local domain, I can login as domain users to ansible2, although the domain admins don't have sudo privileges yet. To change this edit the file located at `/etc/sudoers.d/sys265` and change the file so that it looks similar to the screenshot below. One thing to note is that if the sudoer file has any syntax problems then it could break the entire sudo group, so that no user can use the sudo command. So before editing the file make sure to that it is possible to login as root to ansible2 if something goes wrong. Or use `visudo` to edit the file instead. As well as a screenshot [here](https://github.com/ecrawford-0/SYS265-tech-journal/blob/main/ansible2/sys265) is a link to my config file.

![tech-journal7](https://user-images.githubusercontent.com/61421800/112023428-9e325f80-8b09-11eb-8ece-1f6fb54a4b56.PNG)

## Manage ansible1 with cockpit as well. 

Besides just managing ansible2 on wks01 with cockpit, it is very easy to also manage ansible1 as well with the cockpit dashboard. On ansible2, the cockpit dashboard is not installed by default. Install the cockpit dashboard with the command

```
sudo yum install cockpit-dashboard -y
``` 
Then restart the cockpit service with the command 
```
sudo systemctl restart cockpit
```

Now go back onto wks01, back to the cockpit terminal, and log back in, there should be a dashboard section now. In the lower right corner there is a plus button, click the button and add ansible1. At this point make that cockpit is installed on ansible1. 

![tech-journal8](https://user-images.githubusercontent.com/61421800/112028723-de481100-8b0e-11eb-95ae-82f18418bee2.PNG)

Next enter the ip address/hostname for ansible1 and click connect. 

![tech-journal9](https://user-images.githubusercontent.com/61421800/112028725-dee0a780-8b0e-11eb-94c7-b7e7482ba583.PNG)

Next it will have a message about an unknown host key, click connect

![tech-journal10](https://user-images.githubusercontent.com/61421800/112028726-dee0a780-8b0e-11eb-97e2-ba27f17d3565.PNG)

If everything went correct now you view both ansible1 and ansible2 on the dashboard. 

![tech-journal12](https://user-images.githubusercontent.com/61421800/112028722-de481100-8b0e-11eb-9fbf-6fa434b260f7.PNG)
   
◀️ [back to week 8](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-8) 