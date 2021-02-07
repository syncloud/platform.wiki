To run Syncloud image under docker use the following command:

### Prepare docker

Make sure you are using systemd cgroupdriver

Edit: `/etc/docker/daemon.json`
```
{
  "exec-opts": ["native.cgroupdriver=systemd"]
}
```
Restart: 
```
sudo systemctl restart docker
```

### Start Syncloud container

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