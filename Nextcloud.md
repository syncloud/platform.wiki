## Command line tool (occ)
````
DATA_DIR=/var/snap/nextcloud/common /snap/nextcloud/current/bin/occ-runner
````

This has to be simplified with snap run in future.

## File scan

Sometimes you may want to copy files directly to user's data directory or use disk with existing Nextcloud data directory, run this command to discover them:

````
DATA_DIR=/var/snap/nextcloud/common /snap/nextcloud/current/bin/occ-runner files:scan --all
````