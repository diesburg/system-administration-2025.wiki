## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P4(A-B)_Configure_a_DNS_Server.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=86999dff-6e45-4593-8c2c-b122013941f7)

## Hints for Internal Caching DNS Server (using pfsense):
* If you are using pfSense, use the "DNS Resolver".
* You must "forward" DNS requests that you do not know (are not yet cached).
* Turn off DNSSEC
* Make sure you are forwarding to UNI's servers of 10.16.120.10 and 10.16.120.11 in pfSense General Settings.
* Don't forget to set the LAN and DMZ machines to use pfSense as the DNS instead of the UNI servers.  Check this by issuing: `nslookup google.com` in a cmd window or terminal.

## Hints for External DNS Server (General):
* If you are using bind9, make sure your trusted zones include LAN/DMZ/and WAN subnets
* You must forward DNS requests that you do not know.  [Windows Server Forwarders](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a40447f1-6f07-4ccb-9e6c-b1410126c51b)
* You must have at least one A record and one reverse ptr for your domain
* Pick a domain that does not exist (e.g. nslookup fails on the regular internet)
* I'll want to test the DNS server from the LAN, DMZ, and WAN.  This means you need a test machine on the WAN and should port-forward (see section below)

## Hints for External DNS Server (Windows):
* Creating A records and PTRs for your domains and the need to add pfsense as a forwarder - [Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a40447f1-6f07-4ccb-9e6c-b1410126c51b)

## Hints for Port Forwarding your External DNS Server to your WAN:

* <img width="483" alt="test-machine" src="https://github.com/diesburg/system-administration/assets/41272823/bcde1582-a41d-4d22-9c60-c47a870832ea">

* Create a new virtual machine (e.g. Win 11 desktop).  Give it a WAN IP address.  The next issue will be how to forward requests from the WAN into your private DMZ subnet.  The proper way to do this is to enable Network Address Translation (NAT) to port-forward all external requests to pfsense's external interface on port 53 (the DNS port) to your DNS server.  [Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=af8ac5bd-7545-41bf-8017-b12d0139da45)
* You will need to make a NAT rule in pfsense.  To do this, go to Firewall->NAT. (not Rules)
* There are two important configurations you need to make to make sure a machine from your WAN (private subnet) can port-forward to a DNS server in your DMZ (private subnet):
1. Go into your pfSense browser menu.  Interfaces -> WAN.  Scroll to the second-to-last checkbox and uncheck "Block private networks".  Save.

2. Go into your pfSense browser menu.  System -> Advanced -> "Firewall & NAT" tab.  In the Network Address Translation box, look for "NAT Reflection Mode for Port Fowards".  Select Pure Nat.  Also check the box for "Enable NAT Reflection for 1:1 NAT".