# intro
In this Guide, we will describe the steps to install a ubuntu22.04 based docker with ROS2 Humble. You can of course make the docker the ROS distribution you wish.

If you work on windows, please be careful with your firewall rules, some ports used by ROS/ROS2 may be blocked.

I made a video guide on youtube, in case this one is not clear enough, don't hesitate to check it:

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/9ey9Bfjwi9c/0.jpg)](https://youtu.be/9ey9Bfjwi9c?si=s2Sz3oEgkiHtLj4b)


# Docker Installation
You can work with Docker Desktop or classic CLI docker I'll use docker Desktop fot the windows guide.
# Docker desktop install

In order to install Docker Desktop, you can follow those steps:

1. Go on the official Docker website : https://www.docker.com/products/docker-desktop
2. Click on "Get Started for Free".
3. You may need to create a docker account.
4. Download docker desktop and follow the installation instructions.


Once finished, you're ready to go

# DockerFile
A DockerFile is a file that contains all the necessary instructions to create a Docker image. It describes the environment you want to work in, and you will be able to replicate in the future (what's pretty useful). 
This is the DockerFile is based on ros2 Humble, working on Ubuntu 22.04.  

You can get ros images from 2 sources on docker, please look both:
ros: https://hub.docker.com/_/ros/
osrf/ros: https://hub.docker.com/r/osrf/ros/tags

```docker
#change the distro if needed, you can also use a ubuntu image and make your custom ROS install on it.
FROM ros:humble
#FROM osrf/ros:humble-desktop-full
ARG DEBIAN_FRONTEND=noninteractive

USER root

RUN apt-get update

RUN apt-get install -y build-essential sudo terminator iproute2 gedit lsb-release lsb-core wget nano

RUN adduser user
RUN adduser user sudo
#remove password
RUN passwd -d user

USER user
```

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
    --user=user \
    --env=DISPLAY=host.docker.internal:0 \
    --volume="$(pwd):/mnt" \
    --restart=no \
    --runtime=runc \
    --volume="C:\\:/mnt/c" \
    --network=host -t -d ros2-jazzy-img

```

- (here, we add a DISPLAY environment variable, it will serve for GUI applications, we'll see how to setup that in the next part).
- (the volume parameter is used to make a shared directory between your host machine and your container. Here our root of our C disk (C\\) is located in the /mnt/c directory in our container. Feel free to change the volume location as you wish!)

![docker_desktop_ros](https://github.com/R1leMargoulin/Guides/assets/73824807/cdf9e2d2-364e-43ca-bb70-857d79d2f383)


# GUI on the Docker with Xming
Install Xming : [Xming X Server for Windows](https://sourceforge.net/projects/xming/)

then start X-launch on your host machine. (select "multiple windows") and let 0 as display number (this is the number we settled in the container environment variable).
Then select "Start no client"
Then let "clipboard" on and just click on the "next button"
To finish you can click on "finish". You are now ready!

Now, run your container and launch terminator with the command:
```Bash
terminator -u&
```
You now have your best friend in order to work :)

## other option vcxsrv: 
https://sourceforge.net/projects/vcxsrv/

This solution has more recent updates and crashes less that xming on "big" softwares like gazebo. (I may make a tutoriel in order to run gazebo on docker, but this is an other issue)


# ROS2 install

Don't forget to source your ROS2!
```Bash
source /opt/ros/humble/setup.bash
```
I recommand to set this one to your .bashrc file (of the container user), it will then apply every time you open your terminator.

Ready to work! try to launch rviz through your terminator terminal (you'll see this is SO satisfying 😆)  
you will need to install the package first:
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
