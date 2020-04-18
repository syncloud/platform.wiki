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

### What to include into an app

According snap and to common sense you need to include everything app needs to run and it should not depend on anything except kernel API. This includes databases, web servers, caches and etc. This allows us to safely update apps anytime we want for a fix or a newer version. In future all Linux distributions will be organized like this.

### Building a package locally

Any package requires a build, as you cannot commit binaries to the git. Build script brings all the dependant services (database, language ...) into the right places and creates a single archive using a squashfs (app-[version].snap) which you can install later on the device or publish to our store for everyone to use.

#### Build

This file is a key step of the build process and must be run on Linux while development. Later it is run using drone ci which will download needed docker images for clean build also only on Linux with docker.

````
./build.sh
````

We use Drone CI build server for automated builds with high level steps (pipeline) defined in .drone.yml
It is possible to run done pipeline locally by using [drone cli](https://docs.drone.io/cli/install):

#### Generate .drone.yml from .drone.jsonnet

Jsonnet format is not supported by drone ci but they encourage developers to use it for complex pipeline definition and provide a converter to a supported yml format. Usually both files are stored in the source and every time you change jsonnet you regenerate yml. This may change in future if drone starts to support jsonnet natively.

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
