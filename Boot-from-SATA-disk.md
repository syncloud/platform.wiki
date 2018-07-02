Some boards like Odroid HC1/HC2 have SATA slot. Unfortunately you cannot boot directly from it at the moment. Here is the workaround we use.

1. SD card

    1. Write Syncloud image to SD card using USB/SD adapter.
    2. Reset boot partition label with the following command:
    ````
    tune2fs -U clear /dev/mmcblk0p1
    ````


2. SATA disk

    Write Syncloud image to SATA disk using any USB/SATA adapter

3. Insert both into the board and boot