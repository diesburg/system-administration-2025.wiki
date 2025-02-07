## Project Links:
* [Project Specification](../blob/master/P3B_Setting_up_a_network.pdf)
* Project Introduction Video #1
* Creating pfSense Virtual Machine Video
* Using pfSense Web Interface
* Making a Windows 11 Virtual Machine 
* Using pfSense Web Interface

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
* Log into the web interface of pfsense
* Show me the screens with the firewall rules for the LAN, DMZ, and WAN.
* On a Windows 11 workstation, ping the other Windows 11 workstation, both servers in the DMZ, the WAN gateway, and www.google.com
* On the Linux server, ping the Windows server, both workstations in the LAN (should fail), the WAN gateway, and http://www.google.com/
* On the Windows server, ping the Linux server, both workstations in the LAN (should fail), the WAN gateway, and http://www.google.com/

## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.