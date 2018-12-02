Syncloud supports the following channels:
* stable - only stable versions
* master - all versions

You can install apps from master channel.

Here are steps:

1. Locate your device local ip address either on syncloud.it or through Syncloud iOS/Android app.
2. ssh to your device.
3. Execute the following command in terminal to install an app from master channel.

````
snap.install [app] --channel=master
````