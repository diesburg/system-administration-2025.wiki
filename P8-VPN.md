## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P8_Configure_a_VPN.pdf)
* Project Introduction Video

## Configuration Hints:
* I highly recommend using pfSense as your VPN server.  It makes the most sense because it is the "edge" device.
* You'll probably want to use a split-tunnel configuration on your host computer.  This means that it uses the VPN for all VPN and DMZ subnet requests, but uses your original IP address/DNS server for any other requests (including regular Internet requests).
