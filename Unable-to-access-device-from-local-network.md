### External access mode is disabled

The usual cause for that is incorrect or slow updating DNS from ISP.

Check DNS info from the machine you are trying to access your device with nslookup command line tool:

    nslookup [device name].syncloud.it

#### If you see incorrect IP

You may want to switch your DNS server to 8.8.8.8 (Google DNS)

Test it first:

    nslookup [device name].syncloud.it 8.8.8.8

#### If you see timeout message

Probably your router does not allow DNS which points to a local IP.

Fritzbox for example allows to add an exception: https://en.avm.de/service/fritzbox/fritzbox-7390/knowledge-base/publication/show/663_No-DNS-resolution-of-private-IP-addresses/

### External access is enabled

Some routers do not support accessing devices in local network by their external router IP address (NAT Loopback).
More details here: https://en.m.wikipedia.org/wiki/Hairpinning

You may need to buy a better router with this feature.

You may check your router here:
http://opensimulator.org/wiki/NAT_Loopback_Routers

Or by googling: [your router name and model] nat loopback