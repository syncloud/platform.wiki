To run Syncloud image under docker use the following command:


````
docker run \
  --restart=always \
  --name=syncloud \
  --volume=/storage:/opt/disk/internal \
  --privileged \
  --detach=true \
  --publish=443:443 \
  --publish=80:80 \
  syncloud/platform-amd64
````

Where /storage is a directory on your host with ext4 filesystem

Architectures:
1. platform-amd64
2. platform-arm

It should work on any Linux OS with docker installed.

Open https://localhost (or https://[IP of your docker machine]) in your browser and follow the activation procedure.