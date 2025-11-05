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
after install and restart, go to the tab, log in, allow tools to update. 

## VM creation 
### pfSense VM Creation
Begin by selecting Vitrual Machines in tools 
 select add > New >  and enter in the following information: 

Name: pfSense
Virtual Cores: 2
Memory: 4
Virtual Switch: HyperV-Wan
Storage 10gb

Select create, and wait for the processes to finish
After it is created, right click > settings 
* select Networks > Add network adapter > Lan-Internal
* select Security > uncheck Secure Boot
*
Done!

### Win 11 VM Setup
in order to setup my windows 11 VM I wored directly on the windows server instead of through Windows admin center.  
* to start, navigate to Remote desktop on Windows admin center, and connect with your admin user and passwd   
* next, select SUPER2 > New > Virtual Machine > Name it Windows 11
* Gen 2 > 4096mb of ram > LAN-Internal 
* now select, use existing Virtual hard disk and select the VHDX file > Finish
* make sure to go into the settings and turn off secureboot under Security, and turn ON TPM
<img width="317" height="181" alt="image" src="https://github.com/user-attachments/assets/96f16b8b-123a-40ba-b2e8-24c5ab7c81e8" />   

Done!

## VM Configuration

### pfSense Configuration
* begin by powering on the vm and connecting  
* Press enter through all steps, select the storage module, and reboot
* N for Vlans
* enter in a wan interface name, I stuck with default hn0, do the same for LAN, but with hn1

now lets configure the Wan and LAN Ip's  
* for Wan enter 2 > 1 > then no to DHCP for WAN > enter WAN IP (192.168.3.12)> enter Defualt gateway (192.168.3.250)> Enter Default Gateway > no all other options
* for lan enter 2 > 2> no to dhcp > enter lan ip (10.0.5.2/24) > no default gateway, no to everything else   

In order to finish setup, navigate to your Windows IP and temporarily configure an IP. 
I did the following settings: 
<img width="487" height="367" alt="image" src="https://github.com/user-attachments/assets/a591b963-7a02-4162-9326-3f872f9bae08" />   

now that we have that setup, navigate to 10.0.5.2 in your browser and go through all the setup settings, put in dns servers, reboot, and you are done!  

### DHCP Server Creation
Now we are going to create a dhcp server. Navigate to pfSense> services > dhcp server > lan 
* Select enable DHCP
* Save   

go back to the windows 11 machine, switch to dhcp, and now you are done!







