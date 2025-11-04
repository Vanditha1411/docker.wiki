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