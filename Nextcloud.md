## Command line tool (occ)
````
snap run nextcloud.occ
````

This has to be simplified with snap run in future.

## File scan

Sometimes you may want to copy files directly to user's data directory or use disk with existing Nextcloud data directory, run this command to discover them:

````
snap run nextcloud.occ files:scan --all
````

## Database

To enter a database shell use the folowing command:

````
snap run nextcloud.psql
````