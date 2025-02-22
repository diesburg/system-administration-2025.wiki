## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P4(A-B)_Configure_a_DNS_Server.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=86999dff-6e45-4593-8c2c-b122013941f7)

## Hints for Internal Caching DNS Server (using pfsense):
* If you are using pfSense, use the "DNS Resolver".
* You must "forward" DNS requests that you do not know (are not yet cached).
* Turn off DNSSEC
* Make sure you are forwarding to UNI's servers of 10.16.120.10 and 10.16.120.11 in pfSense General Settings.
* Don't forget to set the LAN and DMZ machines to use pfSense as the DNS instead of the UNI servers.  Check this by issuing: `nslookup google.com` in a cmd window or terminal.
