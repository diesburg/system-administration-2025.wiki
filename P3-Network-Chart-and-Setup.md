## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P3_Setting_up_a_Network.pdf)
* [Project Introduction Video #1](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=3fa9dd69-1a7e-4ee3-a55f-b10d013975c0)
* [Creating pfSense Virtual Machine Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=4624b824-d227-4d58-9037-b10f01392cd5)
* [Using pfSense Web Interface, Making a Windows 11 Virtual Machine Pt 1](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=285860d9-90d1-4732-94b2-b111013a68bb)
* [Making a Windows 11 Virtual Machine Pt 2](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=04618ad4-c7d6-4353-83b5-b114013993a0)
* [Using pfSense Web Interface](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=9e6da1e0-6b5e-48d7-889b-b116013a0f06)

## Network Diagram Hints:
I expect to see the following things labeled on your network diagram
* WAN gateway IP address
* pfSense WAN interface IP address
* pfSense LAN interface IP address
* pfSense DMZ interface IP address
* LAN network address in CIDR notation
* DMZ network address in CIDR notation
* LAN dhcp range for workstations
* Static IP address for Windows Server
* Static IP address for Ubuntu Server
* (Somewhere off to the side) UNI's Internal DNS server IPs for reference

## Bypassing the Microsoft Account
For this class, we want to create a local user account instead of a Microsoft account.  As of Spring 2024, the following will work.
* Disconnect the Ethernet network in vSphere by unchecking the box
* Start the setup
* When prompted for internet, press Shift+F10 (open the command prompt)
* Type OOBE\BYPASSNRO (Out Of Box Experience command)
* The machine will auto-restart, and when you reach the Network page there will be an option for no internet.  You can then create a local account with a username/password.
* After Windows 11 finishes setting up, be sure to go back into vSphere settings to reconnect the Internet.

## Pinging Windows Machines
* By default on Windows servers and Windows 11, incoming pings are disabled by default.  You'll have to enable pings in the Windows Firewall (installed on the individual Windows machines, not pfSense).  When looking for ping settings, you might be surprised to find they are in the "printers" area!

## Testing your Network Setup
You'll need to both set up and create documentation showing steps to do the following:
* Have two Windows 11 machines set up in the LAN with LAN IP addresses
* Have both the Windows and Ubuntu servers set up in the DMZ with DMZ IP addresses

The next step is firewall rules.  By default, if a rule does not exist, then traffic is blocked.  By default, no traffic is allowed from the WAN to either your LAN or DMZ, which is ok for the moment since your servers are not really set up to provide any services yet.  However, you'll want to configure the firewall to:
* Allow network traffic from the LAN to the DMZ (verify by pinging both Windows and Ubuntu servers from Windows 11)
* Allow network traffic from the LAN to the Internet (verify by pining Google from Windows 11)
* Block network traffic from the DMZ to the LAN (verify by pinging a Windows 11 machine from a server)
* Allow network traffic from the DMZ to the Internet (verify by pinging Google from both the Ubuntu and Windows servers)




