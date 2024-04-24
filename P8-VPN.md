## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P8_Configure_a_VPN.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=81042172-96a8-49f0-b16a-b155011d00e9)

## Configuration Hints:
* I highly recommend using pfSense as your VPN server.  It makes the most sense because it is the "edge" device.
* I recommend going with Wireguard unless you want experience with another solution.
* You'll want to go to System -> Package Manager and list the available packages.  If you get an error, make sure pfsense has a good DNS server for itself under System -> General Setup.  (I add UNI's DNS servers: 10.120.16.10 and 10.120.16.11)  You may also need to reboot pfsense, even if you already have these DNS servers entered.
* You'll probably want to use a split-tunnel configuration on your host computer.  This means that it uses the VPN for all VPN and DMZ subnet requests, but uses your original IP address/DNS server for any other requests (including regular Internet requests).
* **Make sure to delete your pre-shared key if you don't use it.**
