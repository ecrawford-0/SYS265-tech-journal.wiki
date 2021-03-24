# Cockpit
The cockpit project is 

## machines used with cockpit
| hostname  | ip address and submask | purpose
| --------- |  ---------   | ------- | 
| ansible2-emily|  10.0.5.234/24 |  | 
| ansible1-emily|  10.0.5.91/24 |  | 
| wks01-emily|  10.0.5.150 | machine used to manage ansible2 and ansible1 with the webgui| 

## Installation
First cockpit needs to be installed on ansible2 use the command:
```
sudo systemctl enable --now cockpit.socket
```
Next on wks01 navigate to 10.0.5.234:9090. It will show an error because the page is using a self signed certificate and the browser doesn't trust it, but at the bottom click proceed anyway. Then there is a login page, use the named admin account and password to login. 
![tech-journal3](https://user-images.githubusercontent.com/61421800/112012680-c87f1f80-8aff-11eb-97d8-82b9efe8cc35.PNG)

## Join ansible2 to the domain
Now to add ansible2 to the emily.local domain on the home page click "join domain" from the homepage, 
![tech-journal4](https://user-images.githubusercontent.com/61421800/112012698-ccab3d00-8aff-11eb-9d85-3d1c1fdef278.PNG)
Next it will bring up a popup menu, enter the domain name as well as a domain admin's username and password.
![tech-journal5](https://user-images.githubusercontent.com/61421800/112023408-98d51500-8b09-11eb-9ba7-aeb0b1d91f08.PNG)

If everything goes well then ansible2 will be joined to the domain and it will show the domain as emily.local instead of join domain.
![tech-journal6](https://user-images.githubusercontent.com/61421800/112023422-9c689c00-8b09-11eb-8aba-2964dd8c6651.PNG)


To add the domain admin account to the sudoers group edit the file located at /etc/sudoers.d/sys265 so that it it looks similar to the screenshot below. One thing to note is that if the sudoer file has any syntax problems then it could break the entire sudo group, so that no user can use the sudo command. So before editing the file make sure to that it is possible to login as root to ansible2 if something goes wrong. Or use `visudo` to edit the file instead.
![tech-journal7](https://user-images.githubusercontent.com/61421800/112023428-9e325f80-8b09-11eb-8ece-1f6fb54a4b56.PNG)

To manage ansible1 with cockpit as well, first install cockpit with the command `sudo yum install cockpit -y`. Next enable and start the service with the commands `sudo systemctl enable cockpit` and `sudo systemctl start cockpit`. Next add cockpit through the firewall with the command `sudo firewall-cmd --add-service=cockpit --permanent. Finally reload the firewall with the command `sudo firewall-cmd --reload`. I also created another account called `emily` as well using the command `useradd emily`, then set the password with the command `passwd emily`. 

Now to manage ansible1 through ansible1 via the dashboard on cockpit, first install the dashboard on ansible2 with the command `sudo yum install cockpit-dashboard -y`. Then restart the cockpit service with the command `sudo systemctl restart cockpit`. Now go back onto wks01, back to the cockpit terminal, and log back in, there should be a dashboard section now. In the lower right corner there is a plus button, click the button and add ansible1 a

![tech-journal8](https://user-images.githubusercontent.com/61421800/112028723-de481100-8b0e-11eb-95ae-82f18418bee2.PNG)

Next enter the ip address/hostname for ansible1 and click connect. 

![tech-journal9](https://user-images.githubusercontent.com/61421800/112028725-dee0a780-8b0e-11eb-94c7-b7e7482ba583.PNG)

Next it will have a message about an unknown host key, click connect

![tech-journal10](https://user-images.githubusercontent.com/61421800/112028726-dee0a780-8b0e-11eb-97e2-ba27f17d3565.PNG)

If everything went correct now you view both ansible1 and ansible2 on the dashboard. 

![tech-journal12](https://user-images.githubusercontent.com/61421800/112028722-de481100-8b0e-11eb-9fbf-6fa434b260f7.PNG)
   
