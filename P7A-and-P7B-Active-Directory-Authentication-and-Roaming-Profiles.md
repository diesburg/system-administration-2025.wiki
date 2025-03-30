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

## Demo Video
* Log into one of your Windows 11 Workstations. (Make sure your other Windows 11 workstation is configured the same way, even though I don't make you show it on the demo video this time.)
  * Log in with a new active directory user.  Make sure your login screen shows that the windows 11 workstation is connected to a domain.
  * Log out.
  * Log in with the second active directory user.
  * Log out.
  * Log in with local administrator
  * Navigate to Local Users and Groups
  * Show me that the active directory users are no longer local users (you have deleted them)


## Turning it in
* Log onto eLearning and go to this class
* Click into the Project Submission Area folder
* Select the correct project link
* Paste two links into the submission area by the deadline:
  * Link to your project documentation in google drive
  * Link to your demo video.
* Also be sure to update your network diagram, even though you don't need to turn in the link.

If you do not submit both links before the project deadline, you will only be eligible for half points for the project.

I will either give you full credit (or half points if turned in late) or a zero grade with feedback.  If you receive a zero grade, it means you need to take a look at my feedback, fix what was missed, and resubmit the project.  You can resubmit the project after the deadline and still receive full points as long as you initially submitted something before the deadline.  Often times, what is missing is something small in the documentation or demo, and it does not take long to fix.  Once I receive your resubmission, I'll check your work again.
