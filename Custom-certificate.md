If you have your own certificate you can install it by replacing these files:

````
/var/snap/platform/common/syncloud.crt
/var/snap/platform/common/syncloud.key
````

Restart web server
````
systemctl restart snap.platform.nginx-public
````