Syncloud supports external drives to store user data from the apps on it.
Currently supported disks should have a partition table and a one partition and ext4 file system on it.

To initialize a fresh drive and erase all data:
1. Open [GParted](https://gparted.org/liveusb.php)
2. Select a drive and make sure it is not your main drive!
3. Create new partition table (Drive -> create Partition Table -> msdos)
4. Create new partition with ext4 file system ()Partition -> New)
5. Apply changes.

![GParted](https://raw.githubusercontent.com/syncloud/platform/master/wiki/images/gparted.png)

