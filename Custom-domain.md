Custom domain activation

If you have a domain you own, make sure you have correct records on your DNS server:

    A [Device IP] example.com
    CNAME *.example.com example.com

If you do not have a DNS server and want to try on your LAN, edit your hosts file:

    [Device IP] example.com (device itself)
    [Device IP] [app].example.com (line per app)