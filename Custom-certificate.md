If you have your own certificate you can install it by replacing these files:

````
/var/snap/platform/current/syncloud.crt
/var/snap/platform/current/syncloud.key
````

Restart web server
````
systemctl restart snap.platform.nginx-public
````