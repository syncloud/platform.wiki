With current installer it is possible to be in a situation with corrupted app config from previous unsuccessful install. We are working on a new Snap based installer. Untill then here is the workaround:

1. Uninstall the app from device UI
2. SSH to your device and run this command (be super carefully typing this and hit enter only when you type the full path):

Check app data dir:
````
ls -la /opt/data/[app]
````
Remove app data directory:
````
rm -rf /opt/data/[app]
````

Where [app] is the app name, for example nextcloud.

3. Install the app again