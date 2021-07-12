Sometimes device's time and date may get out of sync.

Please run these commands using SSH (https://github.com/syncloud/platform/wiki/SSH) to see if fix the problem:

````
date
systemctl status ntp -l
systemctl restart ntp
date
````
