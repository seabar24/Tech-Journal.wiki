# Configuring Nginx
The first part was to setup the nginx compose and config files for the docker image to run off of. This was used by making the nginx.conf for both the main web server and backend. Though in my case, there was trouble with having the backend work so in the demo and test, the frontend web site is the only thing that works. The exact configuration can be found here: https://github.com/seabar24/Tech-Journal/blob/main/SYS265/docker01/nginx-web-server/nginx.conf.

Next would be setting up the docker-compose.yaml file that will deploy the nginx images and have the web server running off of it. This compose file can be found here: https://github.com/seabar24/Tech-Journal/blob/main/SYS265/docker01/nginx-web-server/docker-compose.yaml. In the demo I only showed off the nginx-sean-server image, which in the yaml configuration uses an html page of the nginx server has its default in the volumes. This is a very simple page but can be used as an example to add either blog posts, repositories, or source code. 

After that, I set up the simple html page for nginx web server, which can be found here: https://github.com/seabar24/Tech-Journal/blob/main/SYS265/docker01/nginx-web-server/nginx-sean-server.html. 

## Deploying Nginx
After configuring all that, you use the command: **docker-compose up -d**, and then you can go to http://localhost:_portnumber_ or http://host-ip:_portnumber_ to get to the deployed nginx server. 

### Use of Nginx
In the demo I only showed the Nginx site with no real use or anything. I was thinking of setting up a blog server to run off of it and keep a back-end on a database like mariadb, but I kept running into compatibility problems with the databases in the compose file. As well as having a very baseline knowledge of Docker/Web Servers/Nginx to really be implementing that kind of project. Docker is a very helpful tool in setting up quick images with LAMP capabilities and so much more. 

