Syncloud device will make an attempt to get a real certificate from Let's Encrypt to keep your browser green and connection security verified.

Real certificate can be obtained only if:

* Device port 80 is open to the Internet, for example by creating port mapping (router 80 -> device 80).
* Settings - Access - External Access is enabled (IPv4 only)

For security reasons port 80 is limited for certificate validation purposes only and cannot be changed as this is requirement from Let's Encrypt CA.

Certificate retrieval may take few hours.

To see the logs use settings -> support page and send logs. By default they will be sent to you only unless you include support.