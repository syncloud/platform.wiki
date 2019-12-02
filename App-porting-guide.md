We run a modified Snapd instance on device (https://github.com/syncloud/snapd)

Changes include: Syncloud store support, more systemd parameters and no restrictions (confine, apparmor)

Apps are usual snaps plus Syncloud specific configuration snap hooks.

### Examples
Any Syncloud app can be used as an example for building a new one.
* Complex app: https://github.com/syncloud/nextcloud
* Simple app: https://github.com/syncloud/users

### App directory structure:

* bin: service start scripts
* config: app configs
* hooks: app lifecycle events, currently platform exposes a python library for interaction. Hooks include snap events (install, configure, post refresh) and Syncloud platform events (access change, storage change)
* snap: snap package definition (name, services, commands)
* integration: app integration and ui tests

### Building a package locally
We use Drone build server for automated builds.
The simplest way to build a snap package locally is to run [drone cli](https://docs.drone.io/cli/install):
````
sudo arch=[amd64|arm] /path/to/cli/drone exec --trusted
````

### Install a package on a device
````
snap install --devmode /path/to/package.snap
````
