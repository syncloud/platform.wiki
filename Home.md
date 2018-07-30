Building Syncloud device is easy. You will need some hardware: single-board computer, power adapter, ethernet cable, SD card. You will also need a computer with SD card reader. Just follow the instruction below.
#### Download Image
Here's the list of supported boards and links to image files:

| Board Name | Syncloud Image | Experimental Snap Syncloud Image |
|:-----------|:---------------|:---------------|
| [Banana Pi M1](http://www.banana-pi.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim1-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim1-18.07-snapd.img.xz) |
| [Banana Pi M1+](http://www.banana-pi.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim1-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim1-18.07-snapd.img.xz) |
| [Banana Pi M2](http://www.banana-pi.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim2-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim2-18.07-snapd.img.xz) |
| [Banana Pi M3](http://www.banana-pi.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim3-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-bananapim3-18.07-snapd.img.xz) |
| [Cubieboard](http://cubieboard.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-cubieboard-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-cubieboard-18.07-snapd.img.xz) |
| [Cubieboard 2](http://cubieboard.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-cubieboard2-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-cubieboard2-18.07-snapd.img.xz) |
| [Cubietruck](http://cubieboard.org) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-cubietruck-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-cubietruck-18.07-snapd.img.xz) |
| [BeagleBone Black](http://beagleboard.org/Products/BeagleBone+Black) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-beagleboneblack-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-beagleboneblack-18.07-snapd.img.xz) |
| [Raspberry Pi 2 (B)](http://www.raspberrypi.org/) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-raspberrypi2-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-raspberrypi2-18.07-snapd.img.xz) |
| [Raspberry Pi 3 (B, B+)](http://www.raspberrypi.org/) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-raspberrypi3-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-raspberrypi3-18.07-snapd.img.xz) |
| [ODROID-C2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145457216438) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-c2-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-c2-18.07-snapd.img.xz) |
| [ODROID-XU3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G140448267127) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-snapd.img.xz) |
| [ODROID-HC1](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G150229074080) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-snapd.img.xz) |
| [ODROID-HC2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G151505170472) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-snapd.img.xz) |
| [ODROID-XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-odroid-xu3and4-18.07-snapd.img.xz) |
| [TINKER](https://www.asus.com/uk/Single-Board-Computer/Tinker-Board) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-tinker-18.07-sam.img.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.07/syncloud-tinker-18.07-snapd.img.xz) |
| [Virtual Box](https://www.virtualbox.org/wiki/Downloads) ([instruction](https://github.com/syncloud/platform/wiki/Virtual-Box)) | [Download (stable)](https://github.com/syncloud/platform/releases/download/18.05/syncloud-vbox-18.05-sam.vdi.xz) | [Download (experimental)](https://github.com/syncloud/platform/releases/download/18.05/syncloud-vbox-18.05-snapd.vdi.xz) | 

#### Write Image
Create microSD card (4GB or more) with Syncloud image:

1. Write image to SD card with [Etcher image writer](https://etcher.io)

Be careful and detach other external drives before writing so you do not erase everything from it accidentally.

2. Insert SD card into device and boot it

Your Syncloud device is ready. Follow [this instruction](http://syncloud.org/setup.html) to activate it.

#### SSH

Here are SSH credentials for the device. Login: root, password: syncloud

After activation, root password will be set to device password.