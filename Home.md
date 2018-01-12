Building Syncloud device is easy. You will need some hardware: single-board computer, power adapter, ethernet cable, SD card. You will also need a computer with SD card reader. Just follow the instruction below.
#### Download Image
Here's the list of supported boards and links to image files:

| Board Name | Syncloud Image |
|:-----------|:---------------|
| [Banana Pi M1](http://www.banana-pi.org/shop.html) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-bananapim1-17.10.1-sam.img.xz) |
| [Banana Pi M1+](http://www.banana-pi.org/shop.html) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-bananapim1-17.10.1-sam.img.xz) |
| [Banana Pi M2](http://www.banana-pi.org/shop.html) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-bananapim2-17.10.1-sam.img.xz) |
| [Banana Pi M3](http://www.banana-pi.org/shop.html) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-bananapim3-17.10.1-sam.img.xz) |
| [Cubieboard](http://cubieboard.org/buy) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-cubieboard-17.10.1-sam.img.xz) |
| [Cubieboard 2](http://cubieboard.org/buy) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-cubieboard2-17.10.1-sam.img.xz) |
| [Cubietruck](http://cubieboard.org/buy) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-cubietruck-17.10.1-sam.img.xz) |
| [BeagleBone Black](http://beagleboard.org/Products/BeagleBone+Black) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-beagleboneblack-17.10.1-sam.img.xz) |
| [Raspberry Pi 2 (B)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-raspberrypi2-17.10.1-sam.img.xz) |
| [Raspberry Pi 3 (B)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-raspberrypi3-17.10.1-sam.img.xz) |
| [ODROID-C2](http://www.hardkernel.com/main/shop/good_list.php?lang=en) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-odroid-c2-17.10.1-sam.img.xz) |
| [ODROID-XU3](http://www.hardkernel.com/main/shop/good_list.php?lang=en) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-odroid-xu3and4-17.10.1-sam.img.xz) |
| [ODROID-XU4](http://www.hardkernel.com/main/shop/good_list.php?lang=en) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-odroid-xu3and4-17.10.1-sam.img.xz) |
| [Virtual Box](https://www.virtualbox.org/wiki/Downloads) ([instruction](https://github.com/syncloud/platform/wiki/Virtual-Box)) | [Download](https://github.com/syncloud/platform/releases/download/17.10.1/syncloud-vbox-17.10.1-sam.vdi.xz) |

#### Write Image
Create microSD card (4GB or more) with Syncloud image:

1. Write image to SD card with [Etcher image writer](https://etcher.io)

Be careful and detach other external drives before writing so you do not erase everything from it accidentally.

2. Insert SD card into device and boot it

Your Syncloud device is ready. Follow [this instruction](http://syncloud.org/setup.html) to activate it.

#### SSH

Here are SSH credentials for the device. Login: root, password: syncloud

After activation, root password will be set to device password.