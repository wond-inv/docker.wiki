Welcome to the docker wiki!

Link with remove commands

https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes-pt

Basic Docker File
**********************

FROM node:latest
MAINTAINER  Name
ENV NODE_ENV=production
ENV PORT=3000
COPY . /var/www
WORKDIR /var/www
RUN npm install
ENTRYPOINT ["npm", "start"]
EXPOSE $PORT

Building Docker Image based on Dockerfile
***********************************************

 # docker build -f Dockerfile -t NOME_DO_USUARIO/NOME_DA_IMAGEM
docker build -f Dockerfile -t alexandre/node

Docker RUN
**************
docker run -p 8080:3000 -v "/home/ubuntu:/var/www" -w "/var/www" node npm start

Docker Login
***************
docker login
username & password

Docker Push Image
************************
1) First login by typing sudo docker login in the terminal. Enter username and password

2) Visit your docker account and create a new repository. 

3)docker tag alexandre/node:latest wondinv/docker_node:node_test

4) docker push wondinv/docker_node:node_test

Docker pull from repository
********************************
docker pull wondinv/docker_node:node_test

Docker Inspect
****************
docker inspect iddocontainer

Docker network - Listing docker networks
******************************************
docker network ls

Docker networking- Creating docker networks
******************************************
docker network create -- drive bridge minha-rede

Pinging another container
*****************************
apt-get update && apt-get install iputils-ping -y
