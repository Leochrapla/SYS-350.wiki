## Server Configuration 
### wiping server and installing ubuntu
After getting Ubuntu 24.04.3 installed on a flash drive using Rufus, plug it into your server, and navigate to your IPMI page 
* Restart your server, Press F11 to enter the boot menu
* Select your USB, mine was UEFI: SanDisk
* Run through the installation set user, Name computer SUPER2-Leo
* select disk, erase previous partitions
* finish installation, reboot, and remove USB

### Setting up Ubuntu
First we are going to configure the internet on our server
* navigate to the network icon, select wired connection 1 > settings > ipv4 > set to manual
* now enter the following information: 
<img width="439" height="371" alt="image" src="https://github.com/user-attachments/assets/4e58df97-b567-4055-b0f2-b0e3f0f5fa5e" />  
  
Double check it works, and then move on   

Now that we have our server and internet setup, lets install chrome to add CRD:
* open a command terminal and run: `wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`
* next run `sudo dpkg -i google-chrome-stable_current_amd64.deb`
*Chrome is installed! open it, Sign in, and install CRD


## OpenStack installation
for this, we are going to be following the official OpenStack documentation
* in a terminal, run `sudo snap install openstack`
* next we are going to prepare the device by installing openssh and creating passwordless login
`sunbeam prepare-node-script --bootstrap | bash -x && newgrp snap_daemon` 
* once this is done, the server is ready. now run `sunbeam cluster bootstrap --accept-defaults --role control,compute,storage` this will take a while