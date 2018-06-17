Odroid HC1/2 has both SD Card slot and SATA connector.
To use SATA disk as a root partition do the following:

1. Write Syncloud images to both sd and disk.
2. Check sd card label with this command:

    lsblk -f

3. Find your sd card (/dev/sdb2 in my example) and clear SD card file system label with this command:
    
    sudo tune2fs /dev/sdb2 -U clear

4. Insert both SD Card and SATA disk into the device
5. Boot (power on)