## Project Links:
* [Project Specification](https://github.com/diesburg/system-administration/blob/9e2cd09288290b85bfccde50502546d9e5862c10/P5_Serve_static_web_content_securely.pdf)
* [Project Introduction Video](https://uni.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=75499b3a-b5ea-41d2-904c-b12901392ffa)

## Configuration Hints:
* This project requires port-forwarding from the WAN to the webserver on the DMZ
* For those of you that finished the external DNS server, you will also need to provide A records for the WAN interface of pfsense.  For example, on your WAN machine, perform nslookup <your-domain.com>.  Does it just give back a 192.168.x.x address?  You need to create an additional A record for <your-domain.com> that points to the 10.161.x.x WAN interface.