### External access mode is disabled

The usual cause for that is incorrect or slow updating DNS from ISP.

Check DNS info from the machine you are trying to access your device with nslookup command line tool:

    nslookup [device name].syncloud.it

You may want to switch your DNS server to 8.8.8.8 (Google DNS)

### External access is enabled

Some routers do not support accessing devices in local network by their external router IP address.
More details here: https://en.m.wikipedia.org/wiki/Hairpinning

You may need to buy a better router with this feature.