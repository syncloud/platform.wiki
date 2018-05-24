We run a modified Snapd instance on device (https://github.com/syncloud/snapd)

Changes include: Syncloud store support, more systemd parameters and no restrictions (confine, apparmor)

Apps are usual snaps plus Syncloud specific configuration snap hooks.

Check the following example: https://github.com/syncloud/nextcloud/tree/master/snap