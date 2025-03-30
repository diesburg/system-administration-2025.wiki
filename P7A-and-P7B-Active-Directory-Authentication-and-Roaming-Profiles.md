## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P6(A-B)_Set_up_domain_controller.pdf)
* [Project Introduction Video 7A](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=cfb8784f-4017-4f69-82a3-b137012926ea)
* [Project Introduction Video 7B]

## Configuration Hints:
* Here is a nice guide on how to add your Workstations to the domain once you've promoted Windows 2022 to an AD server: https://woshub.com/add-computer-to-active-directory-domain/
* If you used Linux/bind9 as your DNS server, you need to change your DNS Windows 11 Workstation settings to now point to the Windows domain controller first.  (Windows uses DNS in a hacky way to make active directory work.)
* Take a snapshot in vSphere of your Windows 2022 server before you begin.
* Make sure both of your LAN workstations have different names.
* After adding your LAN workstations to your domain, it's a great idea to remove the local users accounts (only leaving Administrator).
* Active directory actually connects computers to a domain using DNS.  When Windows server asks you to create a domain name, make sure it is different than the ones you've used before.  Something like ad.net or ad.loc is fine.

## How to Test:
* (For 1 point) Can you show me via the login screens on your LAN workstations that they are connected to the active directory domain and that you can log in with a domain user/password?
* (For 1 point) Can you log into LAN workstation #1 with user A and create a file.  Log out.  Can you log into LAN workstation #2 with user A and see the new file?  Can user B log into LAN workstation #1 and see user A's file (they shouldn't)?