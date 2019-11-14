## Command line tool (occ)
````
snap run nextcloud.occ
````

### Preview generator

````
snap run nextcloud.occ preview:generate-all -vvv

````
## File scan

Sometimes you may want to copy files directly to user's data directory or use disk with existing Nextcloud data directory.

Copy your files by attaching storage disk to your PC to this
disk directory: /nextcloud/[user]/files
Then reattach it back to Syncloud device and activate in storage settings.

Scan files to Nextcloud by running this command on the device:
````
snap run nextcloud.occ files:scan --all
````

## Database

To enter a database shell use the folowing command:

````
snap run nextcloud.psql
````

## Upgrade to a specific version

Version 15

````
wget apps.syncloud.org/apps/nextcloud_19102646_$(dpkg --print-architecture).snap

snap install nextcloud_19102646_$(dpkg --print-architecture).snap --devmode
````


Go back to stable

````
snap refresh nextcloud --amend
````