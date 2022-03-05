Version 1.2 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_280_$(dpkg --print-architecture).snap

snap install rocketchat_280_$(dpkg --print-architecture).snap --devmode

```

Version latest

```
snap refresh rocketchat --channel=stable --amend
```