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



 

