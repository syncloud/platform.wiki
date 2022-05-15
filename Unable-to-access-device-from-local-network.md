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

#### Phone DNS issue

Install DNS app [DNSDig on Android](https://play.google.com/store/apps/details?id=com.a2raco.dnsdig) or [Deep Dig on iPhone](https://apps.apple.com/us/app/isc-dig/id1115648880)

Enter your domain name and if get IP. This will tell you if your local DNS provider is good or if you need to switch to 8.8.8.8 (dns.google) for example.

If you do not know how to switch DNS on your phone google can help you.

### External access is enabled

Some routers do not support accessing devices in local network by their external router IP address (NAT Loopback).
More details here: https://en.m.wikipedia.org/wiki/Hairpinning

You may need to buy a better router with this feature.

You may check your router here:
http://opensimulator.org/wiki/NAT_Loopback_Routers

Or by googling: [your router name and model] nat loopback

#### New router

Sometimes you may want to put your new router with NAT Loopback feature in front of your provider's router when you cannot just replace it. In this case you need to put provider's router into a bridge mode first and then your internal router will be able to get a public IP.

https://kb.netgear.com/000028987/When-to-put-modem-into-bridge-mode

#### Hosts file

You may workaround this problem by adding hosts records on each PC:

https://github.com/syncloud/platform/wiki/Custom-domain#hosts-file-only-if-you-have-no-dns-server