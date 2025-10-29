## IPMI Windows Server Setup
### Windows server Installation
first, go to your ipmi, find the remote console, and hit restart, then F11 when you get to the boot menu
*  once in the boot menu, select the U disk, boot into the windows server installer, and begin your installation
* now, select Windows Server Dataceneter (Desktop Experience) 
* Delete ALL Partitions
* install on Disk 0
* run full installation, then remove USB   

now we are going to setup the IP address, disable DHCP
* Select any Ethernet ports connected, disable all but one, and setup the IP address and DNS Servers.
* disable DHCP   
Done!

### HyperV Installation
* Navigate to Local Server > Add Roles and Features
* go through selection, select your server, then Find Hyper-V on the mananger and select add
* continue through selection, under hyperV select Ethernet8
* press install 
after install and restart, go to the tab
