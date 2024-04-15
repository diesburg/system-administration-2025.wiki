## Project Links:
Note: If you are debating between this project and the VPN project, I do recommend you pick the VPN project.
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P7_Create_Centralized_Logging.pdf)
* Project Introduction Video

## Configuration Hints:
* Don't try to get the pfSense logs -- FreeBSD isn't playing nicely.
* Be sure to get syslog on the Ubuntu machine, as well as the Windows event logs from the Windows server and LAN workstations.
* You can completely ignore the WAN workstation for this project.