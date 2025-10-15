# intro
In this Guide, we will describe the steps to install a ubuntu22.04 based docker with ROS2 Humble. You can of course make the docker the ROS distribution you wish.

I made a video guide on youtube, in case this one is not clear enough, don't hesitate to check it:  

**WARNING:** This video is a guide for windows user, the core idea is the same but the commands will be a bit different.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/9ey9Bfjwi9c/0.jpg)](https://youtu.be/9ey9Bfjwi9c?si=s2Sz3oEgkiHtLj4b)

# Docker Installation
# Docker install

In order to install Docker you can go on the official Docker website : https://docs.docker.com/engine/install/ubuntu/

It could be a good Idea to follow this to run docker as non-root user : https://docs.docker.com/engine/install/linux-postinstall/

Once finished, you're ready to go

# DockerFile
A DockerFile is a file that contains all the necessary instructions to create a Docker image. It describes the environment you want to work in, and you will be able to replicate in the future (what's pretty useful). 
This is the DockerFile is based on ros2 Humble, working on Ubuntu 22.04.  

You can get ros images from 2 sources on docker, please look both:
ros: https://hub.docker.com/_/ros/
osrf/ros: https://hub.docker.com/r/osrf/ros/tags


```docker
#change the distro if needed, you can also use a ubuntu image and make your custom ROS install on it.
FROM osrf/ros:humble-desktop-full
#FROM ros:humble
ARG DEBIAN_FRONTEND=noninteractive

USER root

RUN apt-get update

RUN apt-get install -y build-essential sudo terminator iproute2 gedit lsb-release lsb-core wget nano x11-apps

RUN adduser user
RUN adduser user sudo
#remove password
RUN passwd -d user

USER user

ENV DISPLAY=:0
```

The file has to be named "Dockerfile" (with the capital D)


# Create the image from the DockerFile
In a terminal, place yourself in the directory containing the Dockerfile :
```Bash
cd PATH_TO_DOCKERFILE_DIR
```
Then, run this command to create your image : 

```Bash
docker build -t ros2-humble-img 
```


If you work with Visual Studio Code, you can also install the "Docker" extension on it.
Then you can right click on your DockerFile and symply choose **Build image...**  

![buildimagevscode](https://github.com/R1leMargoulin/Guides/assets/73824807/a42c6960-36a4-4f6d-a614-bbb57a9d5512)

Then, you need to give a name to your image, I'll call it **"ros2-humble-img"**

# From Image to Container
Open a terminal and type the following command. (Don't forget to change the name of the image you created (**ros2-humble-img** for me here) and the name of the container you want (**ros2-humble** for me). 

```Bash
docker run \
    --name ros2-humble \
    --privileged \
    --user=user \
    --env=DISPLAY=:0 \
    --volume="$(pwd):/mnt" \
    --restart=no \
    --runtime=runc \
    --network=host -t -d ros2-humble-img
```

- (here, we add a DISPLAY environment variable, it will serve for GUI applications.
- (the volume parameter is used to make a shared directory between your host machine and your container. Change "YOURUSER" and set a path in "PATHYOUWANT" to chose the path of the host machine, and after the ":", you can choose the path on the container to be the corresponding shared folder.

with the command :
```Bash
docker ps
```
you should be able to see the running containers:

![image](https://github.com/user-attachments/assets/611c4cce-1e02-4e2b-b427-4d6432e89b0f)


# GUI apps
Install Xquartz and launch it.

Check in **Xquartz -> Settings -> Security** that "Authorize network client connexion" (or something similar) is checked.

Then in the xterm window of xquartz type the command : `xhost + `

You should run XQuartz before running your container.


You are now ready!

Now, run your container and launch terminator with the following commands:

```Bash
docker start ros2-humble #only if it is not already started + change with your container name
docker exec -it ros2-humble /bin/bash #allows you to access your container's terminal
terminator -u& #will launch terminator
```
you will notice that chen I access my terminal, I can see that my user switch from "erwan" to "user" (this is a Linux terminal as I don't have a mac)
![image](https://github.com/user-attachments/assets/9a62a43b-1ed8-4184-a5e0-15cf80def5b6)


You now have your best friend in order to work :)

# ROS Packages installation

Don't forget to source your ROS2!
```Bash
source /opt/ros/humble/setup.bash
```
I recommand to set this one to your .bashrc file (of the container user), it will then apply every time you open your terminator.

Ready to work! try to launch rviz through your terminator terminal (you'll see this is SO satisfying 😆)  
you will need to install the package first (if you did not took the desktop-full version):
```Bash
sudo apt-get install ros-humble-rviz2
```

then source your bashrc if you added the ros source command:
```Bash
source ~/.bashrc
```
or just resource your ROS2 as we did earlier.

then start your rviz!

```Bash
rviz2
```



# Exporting your Image
If you want to export your Docker Image after your ROS/ROS2 development or with your fresh ROS/ROS2 installation, use those command lines on your host machine:

```Bash
#creating the image
docker commit CONTAINER_NAME_OR_ID NEW_IMG_NAME

#exporting the image in a tar file
docker save NEW_IMG_NAME > PATH_WHERE_YOU_WANNA_SAVE
```
(you can have the container name or id with the **docker ps** command and the image name/id with the **docker images** command.

You are now ready to work with any ROS distribution you want on your machine. No more quadra-boot!

# Outro
Thanks for your reading, I hope this guide will be useful :)  

I'm sure it is not perfect, so please contact me if you see any point of improvement for this Guide!  

Linkedin: https://fr.linkedin.com/in/erwan-martin-76b931199  

mail: erwan.martin666@gmail.com
