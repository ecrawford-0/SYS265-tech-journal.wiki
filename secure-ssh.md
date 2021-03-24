# Secure ssh on Centos7 and Centos8
On both centos7 and centos8, by default ssh is slightly insecure as ssh allows for someone to try login via ssh as the root user. This is a problem as the root user has a lot of power and if an attacker can guess the root password to a machine, then they can do a lot of harm to the system. To prevent this from happening, there is an option in the ssh configuration file can prevent users from sshing as root. As sudo user access config file located `/etc/ssh/sshd_config` at with nano, vi, or any other text editor. Then on the line it says `PermitRootLogin yes`, change that to `PermitRootLogin no`. 
 
![secure-ssh](https://user-images.githubusercontent.com/61421800/112242266-e2b11e80-8c21-11eb-9939-fa88dc773711.PNG)

After restart the ssh service with the command 
```
systemctl restart sshd
```
Now when trying to login as the root user no matter what password is provided, it will never let the user login and it will return permission denied. In the log file located at `/var/log/secure`, it will show the user was denied for logging in as root. As shown in the screenshot below the uid, was not greater than 1000, so the user was denied from logging in. The logic works as the uid of for the root user is typically 0.  

![tech-journal1](https://user-images.githubusercontent.com/61421800/112005809-76d39680-8af9-11eb-9f78-915622ec19bc.PNG)


◀️ [back to week 8](https://github.com/ecrawford-0/SYS265-tech-journal/wiki/Week-8/)