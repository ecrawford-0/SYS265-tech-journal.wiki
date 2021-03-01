# OwnCloud
For this project I decided to do my project on ownCloud, which is a self hosted file sync and share server. I installed this project on docker01 which was a Ubuntu Linux machine.  

 guides followed: https://doc.owncloud.com/server/admin_manual/installation/docker/

## Simple setup 
To simply run owncloud with no custom configurations the process is extremely simple. There are only two steps needed. 
1. Run the command `sudo docker run -e OWNCLOUD_DOMAIN=localhost:8080 -p8080:8080 owncloud/server1` The command will run the owncloud server on the local machine on port 8080.
2. Next navigate to the docker01:8080 via a web browser on another machine, for this I navigated to docker01 via mgmt01. You should get a similar login page. The default username and password are both `admin`
![docker_project_1](https://user-images.githubusercontent.com/61421800/109527706-f5509180-7a81-11eb-8a2e-6233a3487cb5.PNG)
3. You should get a page similar to the screenshot below. The GUI is really similar to google drive. You can upload files  
![docker_project_2](https://user-images.githubusercontent.com/61421800/109527666-e9fd6600-7a81-11eb-8247-a783c6a2298f.PNG)

## Custom setup
While the simple setup is very convenient as the it works right out of the box without any extra configuration. There are a few things I would like to change about the installation. One being the default username and password.

 