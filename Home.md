Building Syncloud device is easy. You will need an arm or an x64 computer, power adapter, ethernet cable, disk or SD card. You will also need a computer to create a boot disk or SD card. Just follow the instruction below.
#### Download Image
Here's the list of supported boards and links to image files:

| Board Name | Syncloud Image |
|:-----------|:---------------|
| [Banana Pi M1](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-bananapim1-19.10.img.xz) |
| [Banana Pi M1+](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-bananapim1-19.10.img.xz) |
| [Banana Pi M2](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-bananapim2-19.10.img.xz) |
| [Banana Pi M3](http://www.banana-pi.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-bananapim3-19.10.img.xz) |
| [Cubieboard](http://cubieboard.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-cubieboard-19.10.img.xz) |
| [Cubieboard 2](http://cubieboard.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-cubieboard2-19.10.img.xz) |
| [Cubietruck](http://cubieboard.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-cubietruck-19.10.img.xz) |
| [BeagleBone Black](http://beagleboard.org/Products/BeagleBone+Black) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-beagleboneblack-19.10.img.xz) |
| [Raspberry Pi 2 (B)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-raspberrypi2-19.10.img.xz) |
| [Raspberry Pi 3 (B, B+)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-raspberrypi3-19.10.img.xz) |
| [Raspberry Pi 4 (B)](http://www.raspberrypi.org/) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-raspberrypi4-19.10.img.xz) |
| [Odroid C2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G145457216438) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-c2-19.10.img.xz) |
| [Odroid XU3](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G140448267127) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-xu3and4-19.10.img.xz) |
| [Odroid HC1](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G150229074090) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-xu3and4-19.10.img.xz) |
| [Odroid HC2](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G151505170472) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-xu3and4-19.10.img.xz) |
| [Odroid XU4](http://www.hardkernel.com/main/products/prdt_info.php?g_code=G143452239825) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-xu3and4-19.10.img.xz) |
| [Odroid N2](https://www.hardkernel.com/shop/odroid-n2-with-4gbyte-ram) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-n2-19.10.img.xz) |
| [Odroid U3](https://www.hardkernel.com/shop/odroid-u3) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-odroid-u3-19.10.img.xz) |
| [Tinker](https://www.asus.com/uk/Single-Board-Computer/Tinker-Board) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-tinker-19.10.img.xz) |
| [Helios4](http://kobol.io/helios4) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-helios4-19.10.img.xz) |
| [Rock64](https://www.pine64.org) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-rock64-19.10.img.xz) |
| Any x86 [Virtual Box](https://www.virtualbox.org/wiki/Downloads) | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-amd64-19.10.vdi.xz), [info](https://github.com/syncloud/platform/wiki/Virtual-Box) |
| Any x64 Linux [Docker](https://www.docker.com/) | [info](https://github.com/syncloud/platform/wiki/Docker)|
| Any x64 Syncloud OS | [Download](https://github.com/syncloud/platform/releases/download/19.10/syncloud-amd64-19.10.img.xz) |

#### Write Image

1. Write image to a disk or SD card with [Etcher image writer](https://etcher.io)

Be careful and detach other external drives before writing so you do not erase everything from it accidentally.

2. Insert disk or SD card into device and boot it.

Your Syncloud device is ready. Follow [this instruction](http://syncloud.org/setup.html) to activate it.

#### SSH

Default SSH credentials for non-activated device. Login: root, password: syncloud

During the activation you will set your own device password which will become also your ssh root password.