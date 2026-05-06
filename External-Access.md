External access can be enabled from Settings - Access section.


### Port mapping

To access your device from the Internet you need to create a port mapping on your router.

Follow documentation for your router. Usually it is very intuitive just open you router's web page.

You need to create a port mapping:

Router port 443 -> Device port 443, TCP

Many Routers use Application form under Firewall settings. You should create application (Syncloud) with the above port mapping and then assign it to your Syncloud device. After that you should be able to enable external access.

### Manual IP

Automatic IP detection allows DNS server to use source IP address of the DNS update request.

In rare cases it is not your public IP then you will need to specify it manually.

### Non default ports

Default port is 443 (HTTPS). When this port is not available on your router you may not be able to access your device from some networks with strict firewall rules.

### Public IP (IPv4) on device

If you have a public IP you do not need to enable external access as your device is already visible from the Internet.

### IPv6 on device

If you have IPv6 it is public by definition and you do not need to enable external access.

You will be able to access your devcie from IPv6 networks only.

To be able to access your device from any network (until everyone migrates to IPv6) you need to ask your provider to give you public IPv4 address (for your router) and enable IPv4 mode for your device (on your router). After that you should be able to enable external access.


### DNS Rebind Protection

Many home routers have a security feature called **DNS Rebind Protection** that silently drops any DNS answer where a public hostname resolves to a private (RFC1918) IP address such as `192.168.x.x`, `10.x.x.x` or `172.16-31.x.x`.

This is a problem for Syncloud because your device's URL (e.g. `myname.syncloud.it`) is a public hostname, but inside your home network it resolves to your device's local IP. Without an exception the router drops the answer and your browser shows "Server not found" / "Server nicht finden", even though the device is online and reachable.

**Fix:** add an exception for `syncloud.it` (and your personal domain, if you use one) in your router's DNS Rebind Protection settings.

#### FRITZ!Box (the most common case)

1. Open the FRITZ!Box web UI: http://fritz.box
2. Go to: **Heimnetz → Netzwerk → Netzwerkeinstellungen**
3. Find the section **"DNS-Rebind-Schutz"**, field **"Hostnamen können auch in privaten IP-Adressen umgewandelt werden:"**
4. Add: `syncloud.it`
5. Click **Übernehmen**.

No reboot is needed. Reload the page in your browser (or use a private window to bypass the browser DNS cache).

#### Other routers

The setting is usually named "DNS Rebind Protection", "DNS Rebinding", or "Block private addresses in responses". Look in the router's network/DNS/security settings and add an exception for `syncloud.it`.

#### Quick test without changing the router

You can confirm rebind protection is the issue by setting your computer's DNS server to a public resolver (e.g. `8.8.8.8` or `1.1.1.1`) — most public resolvers do not strip private-IP answers, so your device will become reachable. This is only a workaround; the proper fix is the router exception above so all devices on your network benefit.