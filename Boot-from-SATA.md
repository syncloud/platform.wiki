Some boards like Odroid HC1/HC2 have SATA slot. Unfortunately you cannot boot directly from it at the moment. Here is the workaround we use.

#### On a PC (prepare)
Install pciutils
````
sudo apt install pciutils
````
1. SD card

    1. Write Syncloud image to SD card using USB/SD adapter (with Etcher).
    2. Find you sd card
       ````
       lsblk -f
       ````
    3. You will see something like this:
       ````
       sdb                                                        
       ├─sdb1 vfat     boot  52AA-6867                            
       └─sdb2 ext4           e139ce78-9841-40fe-8823-96a304a09859
       ````
    4. Reset boot partition label with the following command (for example: /dev/sdb2):
       ````
       sudo tune2fs -U clear /dev/sdb2
       ````

2. SATA disk

    Write Syncloud image to SATA disk using any USB/SATA adapter (with Etcher).

3. Insert both into the board and boot

#### On device (validate)

Install pciutils
````
sudo apt install pciutils
````
To check if you did everything correctly, run this after the boot on the device:

````
lsblk -f
````

You should see something like this output:
````
root@odroid-xu3and4:~# lsblk -f
NAME        FSTYPE LABEL UUID                                 MOUNTPOINT
sdb                                                           
└─sdb1      ext4         902ac45e-f2ac-47e0-a39d-eaf8ec1e693a /opt/disk/external
mmcblk1                                                       
├─mmcblk1p1 vfat   boot  52AA-6867                            
└─mmcblk1p2 ext4                                              
sda                                                           
├─sda2      ext4         e139ce78-9841-40fe-8823-96a304a09859 /
└─sda1      vfat   boot  52AA-6867
````

Fix (if no Linux PC is available)
````
sudo tune2fs -U clear /dev/mmcblk1p2
````
````