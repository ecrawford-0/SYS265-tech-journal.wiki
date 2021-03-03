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

First I created a new directory called `owncloud-docker-server` and downloaded a basic docker-compose yaml file with the command `wget wget https://raw.githubusercontent.com/owncloud/docs/master/modules/admin_manual/examples/installation/docker/docker-compose.yml`

![1](https://user-images.githubusercontent.com/61421800/109676841-15965400-7b47-11eb-9159-46805e14fdb7.PNG)

Next I edited the file as some of the values where set to variables, although I just hard coded the values. Below is what my yaml file looks like. You can also download the file [here](https://drive.google.com/file/d/1ZPWzdQV7AwRu8-T3j2cNnXt0LtBdcqqs/view?usp=sharing), if that link doesn't work the file is [here](https://raw.githubusercontent.com/ecrawford-0/SYS265-tech-journal/main/docker-compose.yml) as well. 

![5](https://user-images.githubusercontent.com/61421800/109872616-a7cb5480-7c3a-11eb-8921-8e2b704f9511.PNG)

![6 (2)](https://user-images.githubusercontent.com/61421800/109872621-a9951800-7c3a-11eb-96d5-af6fada1bb8e.PNG)


After I saved the file and then ran the container with the command `sudo docker-compose up -d` It will pull the mariadb, redis, and owncloud containers, so it will take a few minutes. 

![2](https://user-images.githubusercontent.com/61421800/109679922-006ef480-7b4a-11eb-9784-a372f8ef8b22.PNG)

To make sure everything is running, use the command `sudo docker ps` and there will be three new containers which should have the healthy status

![2 5PNG](https://user-images.githubusercontent.com/61421800/109679909-fea53100-7b49-11eb-9cf5-bfc08b2a7ea6.PNG)

You then should be able to navigate to the webgui and login. One thing to note, if you previously setup owncloud, but changed the admin username or password and want to change it. You need to delete all the data including anything that was on the cloud and other information, so you are essentially reinstalling owncloud. To do this run the command `docker volume prune` 

Below is a screenshot of the webgui with the login as emily rather than admin
![4](https://user-images.githubusercontent.com/61421800/109872923-101a3600-7c3b-11eb-936a-2e0128fd7005.PNG)


