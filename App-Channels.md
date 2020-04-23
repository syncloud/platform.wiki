Syncloud supports the following channels:
* stable - only stable versions
* master - all versions

By default all apps are installed from stable channel using device web UI.

Apps from master channel for testing can be installed using [SSH](https://github.com/syncloud/platform/wiki/SSH)

````
snap install [app] --channel=master
````