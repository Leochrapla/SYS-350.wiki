### ESXi installation 
* Begin by going to Xshare > F25 > ISOs, and locate the ESXi iso; then drag it to your desktop.   
* Navigate to the Microsoft Store and download Rufus.  
* Use Rufus to install the ISO on the drive, and then put the drive in your server once installation is complete.  

### ESXi setup
* Once in the boot menu, select your Flash Drive, and choose Next through the setup. Make sure to * set a root password you remember. Ignore the CPU error.  
Once at the end of the setup, remove the flash drive and select reset.    

### ESXi config   
* After finishing setup, press F2 to enter the config page, then select Configure Management Network. 
* Select Network Adapters, and switch over to vmnic1, then exit back   
* Next, choose IPv4 configuration > Set Static IPv4> and configure your IP, subnet mask, and Default gateway  
* Exit, and select DNS Configuration > Configure your DNS, then exit back to the main page 
From here, you should now have an IP to connect to. Open a web browser, enter the displayed IP address, and log in.  

### Datastore   
* go to the file icon > right click on datastore1 > rename to datastore1-super2  
* Select Datastore Browser > create directory > name it ISO > Upload Xubuntu and pfSense files
<img width="394" height="36" alt="image" src="https://github.com/user-attachments/assets/4612db40-d619-46e6-93cf-b1a0bd111212" />   

### vSwitch Creation  
* navigate to the Network icon > Virtual Switches > Add standard virtual switch   
* name the switch, remove uplink. then click add  
* Navigate to Port groups > Add port group > name i, and select the virtual switch you created 

### Create a pfSense VM 
* Select the VM management page and select New VM   
* select new vm > and name and configure it as follows:  
<img width="314" height="280" alt="image" src="https://github.com/user-attachments/assets/039787fc-149b-414d-93f5-9a54882ce022" />    
   
* Click next > select storage > next  
* once again configure the vm as shown, with 1cpu 2gb of memory and 8gb of storage  
<img width="335" height="100" alt="image" src="https://github.com/user-attachments/assets/bc8e919b-b4c8-4a85-8984-6e1de9025004" /> 

* Select thin-provisioned from the "Hard disk 1" menu. This is important to maximize storage. 
* Select Add network provider, and set to Internal-350   
* Select the CD/DVD drive dropdown > Database ISO File, and locate your pfSense ISO file  
Click next, double-check every detail, and hit finish. 

### pfSense Setup
Once into the vm, press enter through the entire setup, select your storage, say yes to wiping it, and continue until the reboot page, then follow these steps:  
* exit the VM, power it off
* right click the VM > Edit Settings > switch cd/dvd drive to host device  
Create a snapshot, and then power on the machine. 

now we are going to set up the WAN. When prompted, enter vmx0, and hit enter, wait until it loads into the standard view. 
* enter 2 > then no to DHCP for WAN > enter WAN IP > enter LAN IP > Enter Default Gateway > no all other options  

Pause and go to Setup MGMT.

### Setup MGMT
initial setup will be the same as fw, follow this guide: 
* Select the VM management page and select New VM   
* select new vm > and name and configure it as follows: 
<img width="432" height="202" alt="image" src="https://github.com/user-attachments/assets/2546b697-c807-4978-a646-cfea5bbd04d1" />

  




Chrome Remote Desktop Linux Setup   
Set up via SSH, begin, click on Debian package link, download, install directly from the command line, click authorize, use Debian Linux command with/ token, set up PIN, should work.


 
  









