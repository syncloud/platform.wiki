We run a modified [Snapd](https://snapcraft.io) instance on device (https://github.com/syncloud/snapd)

### Syncloud Snapd differences 
* Syncloud store support
* More systemd parameters
* No restrictions (confine, apparmor)

### Syncloud Snap package building differences
* No confine/apparmor definitions needed
* We try to reuse [pre-built binaries](github.com/syncloud/3rdparty) for complex dependencies like languages or databases
* We do not use [snapcraft](https://snapcraft.io/snapcraft) tool and just a plain build.sh to download/compile needed dependencies.

Apps are usual snaps plus Syncloud specific configuration snap hooks.

### Before porting
Ideally app should have a web interface and a way to authenticate against LDAP.
LDAP authentication can be implemented by Syncloud for an app project if they are ready to accept it upstream.

### Examples
Any Syncloud app can be used as an example for building a new one.
* PHP: https://github.com/syncloud/nextcloud
* Python: https://github.com/syncloud/users
* JavaScript (NodeJS): https://github.com/syncloud/rocketchat

### App directory structure:

* **bin**: service start scripts
* **config**: app configs
* **hooks**: app lifecycle events, currently we have a python library for interaction (it is http based so any language can be used). Hooks include snap events (install, configure, post refresh) and Syncloud platform events (access change, storage change)
* **snap**: snap package definition (name, services, commands)
* **integration**: app integration and ui tests
* **build.sh**: build script
* **.drone.jsonnet**: CI build pipeline

### What to include into an app

According snap and to common sense you need to include everything app needs to run and it should not depend on anything except kernel API. This includes databases, web servers, caches and etc. This allows us to safely update apps anytime we want for a fix or a newer version. In future all Linux distributions will be organized like this.

### Building a package locally

Build script brings all the dependent services (database, language ...) into the right places and creates a single archive using a squashfs (app-[version].snap) which you can install later on the device or publish to our store for everyone to use.

### Build

We use [Drone CI](https://docs.drone.io) build server for automated builds with high level steps (pipeline) defined in .drone.yml
It is possible to run done pipeline locally by using [drone cli](https://docs.drone.io/cli/install)

#### Convert .drone.jsonnet to .drone.yml (if modified)

Jsonnet format is not supported by drone ci but they encourage developers to use it for complex pipeline definition and provide a converter to a supported yml format. Usually both files are stored in the source and every time you change jsonnet you regenerate yml. This may change in future if drone starts to support jsonnet natively.

````
/path/to/cli/drone jsonnet --stream
````

#### Build snap package

````
sudo /path/to/cli/drone exec --pipeline=[amd64|arm] --trusted
````


#### Install a package on a device
````
snap install --devmode /path/to/package.snap
````
