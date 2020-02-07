Some boards like Odroid HC1/HC2 have SATA slot. Unfortunately you cannot boot directly from it and not use SD card at the moment.

The workaround is to write special SD image to SD card and SATA image to SATA disk. This way all OS related files and apps themselves will stay on SATA disk.

You still need to keep SD card inserted as it is used to load kernel at the boot.

Do not forget to expand file system from Settings - Storage before installing any app.