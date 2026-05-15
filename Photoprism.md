## Index Nextcloud photos in PhotoPrism

PhotoPrism keeps its library at `/data/photoprism/photos/originals`, separate from Nextcloud. To avoid duplicating files you can symlink a Nextcloud user's files into PhotoPrism's originals folder, then PhotoPrism will index them in place.

```
ln -s /data/nextcloud/<user>/files /data/photoprism/photos/originals/<user>
```

Replace `<user>` with the Nextcloud username. Repeat for each user whose photos you want to index.

Then either click `Index` from the PhotoPrism Library UI, or enable auto-indexing (next section).

## Auto-index new photos

Edit `/var/snap/photoprism/current/config/options.yml` and add:

```
IndexSchedule: "@every 3h"
```

Then restart:

```
sudo snap restart photoprism
```

PhotoPrism will rescan the originals folder on the schedule and pick up anything new uploaded to Nextcloud.

Note: `options.yml` will be overwritten on the next PhotoPrism upgrade — re-add the line after upgrades.

## Replacing Nextcloud Recognize

The Nextcloud `recognize` app does face/object/scene detection inside PHP cron. On home servers with a large photo library it tends to OOM (blows past the 1 GB PHP memory limit) and pile up stuck postgres connections every 15 minutes via cron, eventually wedging Nextcloud.

PhotoPrism does the same job in a standalone Go process with its own database, so it does not affect Nextcloud cron or postgres at all. To switch:

```
sudo snap run nextcloud.occ app:disable recognize
sudo snap restart nextcloud
```

Then install PhotoPrism from the Syncloud App Store and follow the symlink + auto-index sections above.

## WebDAV access

PhotoPrism also exposes its originals folder over WebDAV at `https://<your-device>/originals/`. You can mount it from a desktop file manager, or have Nextcloud's PhotoPrism Services connection sync into it from the PhotoPrism UI.
