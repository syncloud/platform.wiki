**WARNING**: you do not need to do this if you buy a device from us, it is all done and tested.

### Petitboot on older boards

Older Odroid HC4 units (non-LCD revision) ship with a Petitboot firmware in SPI flash that does not correctly boot the current Syncloud image. When you power on, the Petitboot screen appears for about 5 seconds, starts loading the partition, and then hangs on a kernel log line.

If your board is affected, flash the **legacy** HC4 image (linked from the [download list](https://github.com/syncloud/platform/wiki/Home#download-image)). It uses an older kernel that Petitboot on these boards boots correctly; the rootfs is the same as on all other Syncloud images.

Alternatively, the standard image will boot on these boards using the button workaround below.

### Workaround: hold the boot button

**Hold the small button on the underside of the case while powering on the device**. This forces the board to boot directly from the SD card, bypassing Petitboot.

![Odroid HC4 boot button location](https://github.com/syncloud/platform/blob/master/wiki/images/odroid-hc4-button.jpg)

The button must be held every time the board is powered on.

### Permanent fix (optional, requires a working USB keyboard in Petitboot)

If a USB keyboard works when the Petitboot menu is showing, you can disable Petitboot permanently so the button is no longer needed:

1. Power on without pressing the button — Petitboot screen appears.
2. Select **Exit to shell** from the menu.
3. Run:
   ```
   fw_setenv skip_spiboot true
   reboot
   ```
4. All subsequent boots will skip Petitboot automatically and boot from the SD card.

Note: Petitboot on some older boards does not enumerate USB keyboards correctly. If the keyboard does not respond in the Petitboot menu, this workaround is not available — keep using the button approach.
