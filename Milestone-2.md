### DC1 Creation 
Create a new VM with the WinServer2019 ISO
* 2 CPU, 8 GB Ram   
* name it DC1-leo   
* 80gb of storage, thin provisioned
boot up your VM!
make sure to select desktop experience, and press ```ctr+shift+F3``` at admin screen to bypass the password

### DC1 Setup
next, open powershell. for me, my search bar did not work so i had to go to this pc > ``` C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe``` to open it   
* next run sconfig, and select 6 for updates. do any updates nessisary.
* Select 5, > M for manual updates   
*  Select 9 > change to Eastern Time > make sure time is correct  
* go to ESXI and install vmware tools by going to the vm > right click > guest os > install vmware tools 
* next go line by line, entering the following commans from [Here](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1)   
* power off, change cd to base, network to internal, and TAKE A SNAPSHOT   
* power back on, and go to network config

### DC1 Network setup  
Click the network button in the bottom right corner and select change adaptor settings
* right click eth0 > properties > select ipv4 > select set manually, enter the following information: 

### DC1 Domain Controller setup
* select new forest, and enter in leo.local 
* type a password, hit next through to the prereq check 
* hit install, and wait for it to complete, then reboot
after the reboot it is time for us to setup the users 
* select your server > manage> users and comptuers  
* expand leo.local to users >  right click > new > user > enter the following:   
<img width="262" height="228" alt="image" src="https://github.com/user-attachments/assets/e7a4b47a-c23f-4a0b-bb49-50a3cfe5e859" />    

* Hit next, and create a password > select never expires > unselect user must change password 
* find the user you jsut created, right click > properties > Member Of > Add > enter "Domain Admin" and: Enterprise Admin" and apply

### DC1 DNS Records
Select DNS within server manager and right click on your server
* Select DNS manager > dc1 > forward lookup zones > leo.local > right click > new Host > enter in fw-01, and its ip. 
* it will say that it cannot creata ptr zone, so go to Reverse lookup zones, and add a new zone > 10.0.17 as the zone 
* now go back to forward lookup zones, make sure fw-01 and dc1-leo have reverse lookup zones 
* create one for mgmt-01 (10.0.17.100) and vCenter(10.0.17.3) which we have not created yet
* also do one for Super2 (192.168.3.152)

## Installing vCenter 
start by going to mgmgt01 - change the cd to vcsa, connect it, and power on
* once you are in you need to go back to settings and select connect again
* it should pop up with the cd, then navigate to linux UI installer > linux 64 > open terminal in this folder > run ```./installer``` to open the UI isntaller   
* hit install > next > set name to super1.leo.local > admin to root > and set a secure password
* name the VM vcenter, set another root password > select small for settings > THIN PROVISION. 
* Fill the next page with the following info: 
<img width="415" height="328" alt="image" src="https://github.com/user-attachments/assets/936cea6a-eea0-4096-996b-104c18b357bc" />     
 
* after, make sure everything is ready > install stage 1!
* once stage 1 is done, move on to stage 2, and select sync with exsi host, leave ssh disabled
* enter in vsphere.local for you sso, enter a strong password > opt out of the next screen, and install again!
* after completion, navigate to vcenter.leo.local in a web browser and sign in using adminstrator@vsphere.local
* next to update it, navigate to https://vcenter.leo.local:5480 and login with you root info
* navigate to update > check updates for CD-ROM and URL. atp i was unable to update so i skipped this step
now, we will install a datacenter 
* right click your vcenter > new data center > named SYS-350 
* right click SYS-350 > add new host > name super2.leo.local
* enter in your root credentials > next > next through eval 
Done with Vsphere config!   

### SSO Integration
Begin by joining vCenter to the domain 
* go to administration > Single sign on > Configuration > login with credentials 
* then go to add, and make sure you add it in as an identity, then reboot
* after reboot, go to administration > global permissions > Add > select leo.local > add your user to adminstrator 
* now logout, log back in, and you are done!!!










