Sometimes device's time and date may get out of sync.

Please run these commands using SSH (https://github.com/syncloud/platform/wiki/SSH) to see if fixes the problem:

````
service ntp stop
ntpd -gq
service ntp start
````
