### Devices
Currently we do not sell any pre-configured multi disk devices.

But there are many options on the market (arm, amd64), here a list of relatively cheap examples:

* Helios 4/64 (https://wiki.kobol.io/helios4/syncloud/) 
* Shuttle XH270, 4 disks (barebone)
* Shuttle XH110V, 2 disks (barebone)
* Asus VM65N, 2 disks (not barebone)
* Gigabyte BRIX Gaming BNi7HG4-950 (barebpne)
* Many Intel NUK support multiple disks (barebone)

### RAID
Refer to this documentation to create a RAID: https://wiki.kobol.io/helios4/mdadm

1. Create a single partition table on raid disk
2. Format the partition with ext4 filesystem
3. Make sure it is not mounted
4. Do not use Storage Format button
5. Activate: Settings - Storage Activate 

### Proper Syncloud UI support
Issue: https://github.com/syncloud/platform/issues/571