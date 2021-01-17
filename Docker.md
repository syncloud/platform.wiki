To run Syncloud image under docker use the following command:

````
docker create --privileged --name syncloud -p 443:443 -p 80:80 -p 81:81 -v /storage:/opt/disk/internal syncloud/platform-buster-[amd64|arm] /sbin/init

docker start syncloud

````

Where /storage is a directory on your host with ext4 filesystem

It should work on any Linux OS with docker installed.

Open https://localhost (or https://[IP of your docker machine]) in your browser and follow the activation procedure.