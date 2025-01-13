## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P1_Getting_Started_With_Linux.pdf)
* [Project Introduction Video #1]
* [Project Introduction Video #2]

## Demo Video:
* Log into your server.  You do not have to run the following commands with sudo.
* Run the command `ip a` so that I can see your IP address
* Run the command `resolvctl status` so that I can see your dns servers
* Run the command `ping -c 3 www.google.com` so that I can see you are connected to the Internet.

## Configuration Hints:
* If you want to change the network IP after installation, you need to go into /etc/netplan/ and edit the .yaml file.  Then issue 'sudo netplan apply' on the command line.
* You can edit files by using the command line editor nano.  You save and exit by holding down CTRL plus tapping x.