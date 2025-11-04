# Docker

# # >>Assignment 1

## Tasks To Be Performed:
### 1.Pull Ubuntu container
### 2.Run this container and map port 80 on the local 
### 3.Install Apache2 on this container 
### 4.Check if you are able to access the Apache page on your browser

 
## commands

***

###    1 sudo apt update
###    2 sudo apt install docker.io
###    3 docker --version
###    4 sudo docker pull ubuntu
###    5 sudo docker images
###    6 sudo docker ps
###    7 sudo docker ps -a
###    8 sudo docker run -itd -p 80:80 ubuntu
###    9 sudo docker ps
###    10 sudo docker exec -it 6b488a8a5f8c bash
###    11 history



###     1  apt-get update
###     2  apt install apache2 -y
###     3  service apache2 status
###     4  service apache2 start
###     5  service apache2 status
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
###    13  sudo docker ps
###    14  sudo docker commit 6b488a8a5f8c new-task
###    15  sudo docker images
###    16  sudo docker run -itd -p 81:80 new-task
###    17  sudo docker exec -it 05150b51fb613778ee3a10d2701b498589c160c2f4c8fb5a79fe7a7578fd6036 bash
###    18  sudo docker ps
###    19  sudo docker exec -it 05150b51fb613778ee3a10d2701b498589c160c2f4c8fb5a79fe7a7578fd6036 bash





