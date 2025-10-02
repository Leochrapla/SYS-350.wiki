## Nested VM Setup 
### DNS Setup
Begin by going to DC1 and pulling up Server Manager 
Navigate to DNS  > DNS Manager > add three new A and PTR records for the following  
* nested1: 10.0.17.20  
* nested2: 10.0.17.30 
* nested3: 10.0.17.40 

### ESXI File method
since we have to make the VM on VCenter, but we can only access it from our mgmt box, we need to first upload it to our database, then navigate to the database on mgmt and dowload the OVA File   

### VM Installation 
to Begin, select SYS-350 > Add > Deploy OVF Template > Select Local File > select ovf file  
* change the name to nested1 (or 2 or 3)  
* next through, accept license agreement
* select datastore1 > switch to thin provisioned
* select 350-internal
Enter the following information, changing for nested 2 and 3, respectively.
<img width="287" height="213" alt="image" src="https://github.com/user-attachments/assets/ab268aa2-5d0b-41f4-92c3-194a58aea01d" />   

### Fixing network issue on 350-internal  
there is an issue with networking with our current setup, so
* go to your ESXI Host > network > 350 internal > edit settings > networking and make the following changes:   
<img width="831" height="218" alt="image" src="https://github.com/user-attachments/assets/63d2a5d6-6dca-4a8a-b18c-c47dab019a06" />  
 
## DHCP on AD  

### DHCP Installation
 Begin by navigating to DC1 > Server Manager > Manage > Add Roles and Features
* Select the DHCP server, and next through options
* After installation, select Configure DHCP 
* double-check that the user is correct, then commit

### DHCP Configuration 
* select DHCP server > Tools > DHCP expand dc1-leo.leo.local
* select ipv4, and it will prompt you to create a scope 
* right click IPv4 > New Scope
* Name it 350-internal > Imput the following settings 
<img width="364" height="281" alt="image" src="https://github.com/user-attachments/assets/6471ac22-badf-4623-85fe-82129179c2f2" />
 
* Next through exclusions > keep leasse at 8 days 
* select yes for configure options > enter in default gateway > next through the rest   
Finished!

## Template Creation

### Template1 VM creation
go through the usual steps of setting up a new Xubuntu VM, on 350-internal with a DHCP IP. Insure that you thin provision. once done, restart, and disconnect the cd before turning back on.  
* now we are going to install vmware tools. run `sudo apt update` followed by `sudo apt install -y open-vm-tools-desktop` 
* also, install perl: `sudo apt install -y perl`
now exit, shut down, and take a snapshot called base

### creating the template
* on VSphere navigate to template1 > actions > Template > Convert to template > confirm 
* next, go to the three line menu > Policy and Profiles > VM Customization Specification > New > name it Ubuntu Specification > select linux for Target guest OS > and enter the following info as you create it:   
<img width="597" height="433" alt="image" src="https://github.com/user-attachments/assets/c8714edb-46bc-4950-b05c-a82fe534c169" />
 
now you have a template to create VMs from 

### Create a VM from a Template 
* Right Click SYS-350 > Add a new vm > Select Deploy from template 
* Select Data Center > Template1 > name it Ubuntu01-leo > next > Select Customize the operating system > Select Ubuntu Specification on the next screen. Click Finish. 
Congratulations, you have created a VM from a template!

### Repeating steps with rocky VM 
* go through the usual steps of setting up a vm, this time using centOS8, with a rocky 8 iso attached. make sure to thin provision. name it rockytemplate
* create a deployer user, root password, and select your disk. 
* Finish the installation. before restart, powerdown > remove iso > start
* once in, login as root, and run the following commands to install vmware tools and perl
* 'dnf update -y' then 'dnf install -y open-vm-tools'
* install perl: 'dnf install -y perl'   

now we are going to create the template: 
* same steps as above: rockytemplate > actions > Template > Convert to template > confirm 
* next, go to the three line menu > Policy aization Specification > New > name it rocky8-Specification > select linux for Target guest OS > and enter the following info as you create it:     
<img width="553" height="404" alt="image" src="https://github.com/user-attachments/assets/d332d4de-2bed-49c2-ae37-a1bd582136b4" />
 
Now we are going to create the vm with the template:
* same steps as last time, Right click 350 > New virtual machine > Deploy from template > Data Center > rockytemplate > name it rocky01-leo > next
* select datastore1 > Thin Provision > Customize this operating system > select rocky8-Specification > set the following then hit finish: 
<img width="482" height="323" alt="image" src="https://github.com/user-attachments/assets/ebd342ef-fc60-4569-99be-f8f3f62ac427" />   

  
ALL DONE!

 


 



 

