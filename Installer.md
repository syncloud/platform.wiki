Syncloud uses a nodifued version of snapd to be able to use a plain http based backend app store.

### Manual upgrade

````
curl https://raw.githubusercontent.com/syncloud/platform/master/bin/upgrade-snapd.sh | bash -s stable
````