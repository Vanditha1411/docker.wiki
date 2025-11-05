# Docker

# # >>Assignment 1

## Tasks To Be Performed:
### 1.Pull Ubuntu container
### 2.Run this container and map port 80 on the local 
### 3.Install Apache2 on this container 
### 4.Check if you are able to access the Apache page on your browser

Launch an ec2 instance and connect with it
 
## commands

***

###    1 sudo apt update
after connecting with our ec2 firstly we have to update our machine
###    2 sudo apt install docker.io
install docker after updating
###    3 docker --version
To know docker is successfully installed or not and to know version of docker 
###    4 sudo docker pull ubuntu
pulls the image from repository 
###    5 sudo docker images
To check images and check whether our ubuntu image got installed or not
###    6 sudo docker ps
to see the containers in running state ,we cant find any containers here because we have not created
###    7 sudo docker ps -a
to see the containers in running state,we cant find any
###    8 sudo docker run -itd -p 80:80 ubuntu
Creating container,have to mention the port since the problem statement asks, here id will be created
###    9 sudo docker ps
to check our container is present or not 
###    10 sudo docker exec -it 6b488a8a5f8c bash
to go inside this container or to start the container
-it to run in interactive mode
6b488a8a5f8c container 
###     1  apt-get update
now before installing apache 2 server we have to update 
###     2  apt install apache2 -y
###     3  service apache2 status
to check status of apache2( whether it is running or not), now it will be not running
###     4  service apache2 start
to run our apache2 server and expose this page 
###     5  service apache2 status
now your apache2 server will be running, copy public ip address of ur instance and paste in your browser along with :80 because we have used port 80
###     6  history



## >>Assignment 2

## Tasks To Be Performed:
### 1. Save the image created in assignment 1 as a Docker image
### 2. Launch container from this new image and map the port to 81
### 3. Go inside the container and start the Apache2 service
### 4. Check if you are able to access it on the browser

### > commands

###     8  service apache2 status
###     9  service apache2 start
###    10  service apache2 status

###    12  clear
to clear the screen
###    13  sudo docker ps
###    14  sudo docker commit 6b488a8a5f8c new-task
###    15  sudo docker images
###    16  sudo docker run -itd -p 81:80 new-task
###    17  sudo docker exec -it 05150b51fb613778ee3a10d2701b498589c160c2f4c8fb5a79fe7a7578fd6036 bash
###    18  sudo docker ps
###    19  sudo docker exec -it 05150b51fb613778ee3a10d2701b498589c160c2f4c8fb5a79fe7a7578fd6036 bash


## >>Assignment 3
## Tasks To Be Performed:
### 1. Use the saved image in the previous assignment
### 2. Upload this image on Docker Hub
### 3. On a separate machine pull this Docker Hub image and launch it on port
### 80
### 4. Start the Apache2 service
### 5. Verify if you are able to see the Apache2 service

## Commands

###    21  sudo docker login
###    22  sudo docker images
###    23  sudo docker tag new-task pass1920/docker1
###    24  sudo docker images
###    25  sudo docker push pass1920/docker1
###    26  history

###     1  apt-get update
###     2  apt install apache2 -y
###     3  service apache2 status
###     4  service apache2 start
###     5  service apache2 status
###     6  history
###     7  exit
###     8  service apache2 start
###     9  history



## >>Assignment 4

### Tasks To Be Performed:
### Create a Dockerfile with the following specs:
### ● Ubuntu container
### ● Apache2 installed
### ● Apache2 should automatically run once the container starts

### Commands

###    28  sudo nano Dockerfile
###    29  sudo docker build . -t doc
###    30  sudo docker images
###    31  sudo docker run -itd -p 99:80 doc
###    32  sudo docker ps

### From ubuntu
### RUN apt-get update
### RUN apt install apache2 -y
### ENTRYPOINT apachectl -D FOREGROUND



## >>Assignment 5

### Tasks To Be Performed:
### 1. Create a sample HTML file
### 2. Use the Dockerfile from the previous task
### 3. Replace this sample HTML file inside the Docker container with the default
### page

### Commands

###    34  sudo cat Dockerfile 
###    35  sudo nano index.html
###    36  sudo nano Dockerfile 
###    37  sudo docker build . -t work-5
###    38  sudo docker run -itd -p 101:80 work-5
###    39  curl 18.209.16.12:101
###    40  sudo docker run -itd -p 120:80 work-5
###    41  history

### From ubuntu
### RUN apt-get update
### RUN apt install apache2 -y
### ADD index.html /var/www/html/
### ENTRYPOINT apachectl -D FOREGROUND

### <h1>this is mang</h1>
### <h3>this is a docker assignment class</h3>


