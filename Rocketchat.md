### Make existing user admin

Open mongo shell
```
/snap/rocketchat/current/mongodb/bin/mongo.sh localhost/rocketchat
```

Run command (where "user" is your name)
```
db.users.update({username:'user'}, {$set: {'roles' : [ "admin" ]}});
```

### Push Notifications

https://docs.rocket.chat/guides/administration/admin-panel/settings/push-notifications-admin-guide

### Old Versions

Version 1.1

```
wget apps.syncloud.org/apps/rocketchat_190609478_$(dpkg --print-architecture).snap

snap install rocketchat_190609478_$(dpkg --print-architecture).snap --devmode

```

Version 1.2 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_280_$(dpkg --print-architecture).snap

snap install rocketchat_280_$(dpkg --print-architecture).snap --devmode

```
Version 1.3 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_294_$(dpkg --print-architecture).snap

snap install rocketchat_294_$(dpkg --print-architecture).snap --devmode

```

Version 2.0 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_299_$(dpkg --print-architecture).snap

snap install rocketchat_299_$(dpkg --print-architecture).snap --devmode

```

Version 2.1 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_312_$(dpkg --print-architecture).snap

snap install rocketchat_312_$(dpkg --print-architecture).snap --devmode

```

Version 2.4 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_321_$(dpkg --print-architecture).snap

snap install rocketchat_321_$(dpkg --print-architecture).snap --devmode

```
Version 3.0 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_337_$(dpkg --print-architecture).snap

snap install rocketchat_337_$(dpkg --print-architecture).snap --devmode

```
Version 3.10 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_347_$(dpkg --print-architecture).snap

snap install rocketchat_347_$(dpkg --print-architecture).snap --devmode

```
Version 3.18 (only x64)

```
wget apps.syncloud.org/apps/rocketchat_353_$(dpkg --print-architecture).snap

snap install rocketchat_353_$(dpkg --print-architecture).snap --devmode

```
Version 4.2 (x64 and arm64)

```
wget apps.syncloud.org/apps/rocketchat_370_$(dpkg --print-architecture).snap

snap install rocketchat_370_$(dpkg --print-architecture).snap --devmode

```



Version latest

```
snap refresh rocketchat --channel=stable --amend
```