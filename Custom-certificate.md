If you have your own certificate you can install it by replacing these files:

````
/opt/data/platform/syncloud.crt
/opt/data/platform/syncloud.key
````

Restart web server
````
systemctl restart platform.nginx-public
````