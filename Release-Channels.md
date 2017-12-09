#### What is Release Channel?
Release channel defines what version of Syncloud platform and Syncloud apps your device can use. Some release channels are for all users others are for developers only.

There are following release channels of Syncloud:
* stable - only stable versions
* master - all versions

#### Change Release Channel
You can change release channel your device is using. Here are steps:

1. Locate your device local ip address either on syncloud.it or through Syncloud iOS/Android app.
2. ssh to your device.
3. Execute the following command in terminal to switch to master release channel.

   `/opt/app/sam/bin/sam update --release=master`