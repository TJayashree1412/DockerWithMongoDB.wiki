docker --version

to see the existing images: sudo docker images

sudo docker ps -a
sudo docker logs <container name>

sudo docker pull <image name>:<tag name>

sudo service mongodb status
sudo service mongodb stop

 sudo docker run -p(port mapping) 27017:27107 -d mongo:3.4-jessie
  sudo docker run -p 27017:27017 -v(volume mapping) /my/own/datadir:/data/db -d mongo:3.4-jessie
sudo docker stop <container name>

sudo docker login