## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P4(A-B)_Configure_a_DNS_Server.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=86999dff-6e45-4593-8c2c-b122013941f7)

## Hints for Internal Caching DNS Server (using pfsense):
* Hint 1
* Hint 2

## Hints for External DNS Server (General):
* Hint 1
* Hint 2

## Hints for External DNS Server (Windows):
* Creating A records and PTRs for your domains and the need to add pfsense as a forwarder - [Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a40447f1-6f07-4ccb-9e6c-b1410126c51b)

## Hints for Port Forwarding your External DNS Server to your WAN:

* <img width="483" alt="test-machine" src="https://github.com/diesburg/system-administration/assets/41272823/bcde1582-a41d-4d22-9c60-c47a870832ea">

* Create a new virtual machine (e.g. Win 11 desktop).  Give it a WAN IP address.  The next issue will be how to forward requests from the WAN into your private DMZ subnet.  The proper way to do this is to enable Network Address Translation (NAT) to port-forward all external requests to pfsense's external interface on port 53 (the DNS port) to your DNS server.  [Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=af8ac5bd-7545-41bf-8017-b12d0139da45)