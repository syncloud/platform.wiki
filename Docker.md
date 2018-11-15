To run Syncloud image under docker use the following command:

````
docker create --name syncloud -p 443:443 -p 80;80 -p 81:81 -v /storage:/opt/disk/internal syncloud/systemd-amd64 /sbin/init

docker start syncloud

````