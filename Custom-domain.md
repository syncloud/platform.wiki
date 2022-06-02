If you do not want to use our domain service (syncloud.it) you can activate device with your own custom domain which is mainly for development purposes.

You will NOT be able to use the following features:
1. Update dynamic IP address for your domain.
2. Real certificate for your domain.
Both features are available for personal domain if you subscribe to our [Premium Plan](https://github.com/syncloud/platform/wiki/Managed-domain).

Other than this there is no limitation in device or apps.

### DNS Server
If you have a domain you own, make sure you have correct records on your DNS server:

    A [IPv4] example.com
    AAAA [IPv6] example.com
    CNAME *.example.com example.com

Second line is a wildcard record, on some DNS providers you can just enable wildcard feature for your domain.

## IPv4
It should be one of these:
* Device IP If your device has a public IP
* Router's IP (request public IP from ISP you do not have one). Create corresponding port mappings to your device.

## IPv6 
DNS should point to device IP as IPv6 is always public.

### Hosts file (only if you have no DNS Server)

This section is about hosts file on each client PC which you are using to access Syncloud device.

Hosts file on a device should stay untouched.

If you do not have a DNS server and want to try Syncloud on your LAN, edit your hosts file:

    [Public IP] example.com (device itself)
    [Public IP] [app].example.com (line per app)

Linix: /etc/hosts

Windows: c:\System32\drivers\etc\hosts

### Port mappings
If you do not have public IP on your device you should use your Router's IP and  set port forwarding to your device:

    443 -> [Device IP]:443

#### Dynamic IP address

In many cases your Internet provider by default will provide your router/modem with dynamic piblic IP address which will change every day or so.

In that case you may want to buy a static public IP which never changes feom your Internet peovider.

Another option is to check your dns provider if they have a way to update your IP every day, many dns providera have that feature. In that case you will have to run a simple command (they should provide more info) on your device every 10 minutes.

### Activate you device

Access your device with ip address or use Android Syncloud app.

Activate using your custom domain.