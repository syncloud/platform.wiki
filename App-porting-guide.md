We run a modified Snapd instance on device (https://github.com/syncloud/snapd)

Changes include: Syncloud store support, more systemd parameters and no restrictions (confine, apparmor)

Apps are usual snaps plus Syncloud specific configuration snap hooks.

### Examples
Any Syncloud app can be used as an example for building a new one.
* Complex app: https://github.com/syncloud/nextcloud
* Simple app: https://github.com/syncloud/users

### App directory structure:

* **bin**: service start scripts
* **config**: app configs
* **hooks**: app lifecycle events, currently platform exposes a python library for interaction. Hooks include snap events (install, configure, post refresh) and Syncloud platform events (access change, storage change)
* **snap**: snap package definition (name, services, commands)
* **integration**: app integration and ui tests
* **build.sh**: build script
* **.drone.jsonnet**: CI build pipeline

### Building a package locally

#### Build
````
./build.sh
````

We use Drone build server for automated builds.
It is possible to run done pipelin locally by using [drone cli](https://docs.drone.io/cli/install):

#### Generate .drone.yml from .drone.jsonnet
````
/path/to/cli/drone jsonnet --stream
````


````
sudo arch=[amd64|arm] /path/to/cli/drone exec --trusted
````


### Install a package on a device
````
snap install --devmode /path/to/package.snap
````
