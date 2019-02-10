Building Syncloud device is easy. You will need some hardware: single-board computer, power adapter, ethernet cable, SD card. You will also need a computer with SD card reader. Just follow the instruction below.
#### Download Image
Here's the list of supported boards and links to image files:

| Board Name | Syncloud Image |
|:-----------|:---------------|
| [Banana Pi M1](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-bananapim1-18.11.img.xz) |
| [Banana Pi M1+](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-bananapim1-18.11.img.xz) |
| [Banana Pi M2](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-bananapim2-18.11.img.xz) |
| [Banana Pi M3](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-bananapim3-18.11.img.xz) |
| [Cubieboard](http://cubieboard.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-cubieboard-18.11.img.xz) |
| [Cubieboard 2](http://cubieboard.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-cubieboard2-18.11.img.xz) |
| [Cubietruck](http://cubieboard.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-cubietruck-18.11.img.xz) |
| [BeagleBone Black](http://beagleboard.org/Products/BeagleBone+Black) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-beagleboneblack-18.11.img.xz) |
| [Raspberry Pi 2 (B)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-raspberrypi2-18.11.img.xz) |
| [Raspberry Pi 3 (B, B+)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-raspberrypi3-18.11.img.xz) |
| [Odroid C2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145457216438) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-odroid-c2-18.11.img.xz) |
| [Odroid XU3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G140448267127) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-odroid-xu3and4-18.11.img.xz) |
| [Odroid HC1](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G150229074090) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-odroid-xu3and4-18.11.img.xz) |
| [Odroid HC2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G151505170472) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-odroid-xu3and4-18.11.img.xz) |
| [Odroid XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-odroid-xu3and4-18.11.img.xz) |
| [Tinker](https://www.asus.com/uk/Single-Board-Computer/Tinker-Board) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-tinker-18.11.img.xz) |
| [Helios4](http://kobol.io/helios4) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-helios4-18.11.img.xz) |
| [Rock64](https://www.pine64.org) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-rock64-18.11.img.xz) |
| [Virtual Box](https://www.virtualbox.org/wiki/Downloads) | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-vbox-18.11.vdi.xz) [instruction](https://github.com/syncloud/platform/wiki/Virtual-Box) |
| [Docker](https://www.docker.com/) | [instruction](https://github.com/syncloud/platform/wiki/Docker)|
| [amd64] | [Download](https://github.com/syncloud/platform/releases/download/18.11/syncloud-amd64-19.02.img.xz) |

#### Write Image
Create microSD card (4GB or more) with Syncloud image:

1. Write image to SD card with [Etcher image writer](https://etcher.io)

Be careful and detach other external drives before writing so you do not erase everything from it accidentally.

2. Insert SD card into device and boot it

Your Syncloud device is ready. Follow [this instruction](http://syncloud.org/setup.html) to activate it.

#### SSH

Here are SSH credentials for the device. Login: root, password: syncloud

After activation, root password will be set to device password.