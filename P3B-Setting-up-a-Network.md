## Project Links:
* Project Specification
* Project Introduction Video #1
* Creating pfSense Virtual Machine Video
* Using pfSense Web Interface
* Making a Windows 11 Virtual Machine 
* Using pfSense Web Interface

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

## Demo Video
* Log into your server as administrator.  
* Click in the search bar, type `cmd`, and hit enter to bring up a command prompt.
* Run the command `ipconfig` so that I can see your IP address
* Run the command `nslookup` so that I can see your dns servers, then type `quit` and hit enter to quit the nslookup program.
* Run the command `ping www.google.com` so that I can see you are connected to the Internet.

## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.