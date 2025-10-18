LCD

```
sudo curl -Lo /usr/bin/odroidhc4-display https://github.com/ChandlerSwift/odroidhc4-display/releases/download/v0.2/odroidhc4-display
sudo chmod +x /usr/bin/odroidhc4-display
sudo curl -Lo /etc/systemd/system/odroidhc4-display.service https://raw.githubusercontent.com/ChandlerSwift/odroidhc4-display/main/odroidhc4-display.service
sudo systemctl daemon-reload
sudo systemctl enable --now odroidhc4-display
sync
```