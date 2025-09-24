Milestone 3 
### Vswitch creation 
* Navigate to Hosts > Virtual Switches > Add > and create two virtual switches, DMZ and MGMT 
* then go to port groups > Add > add two port groups, DMZ and MGMT
* next go to your pfsense vm and add two network adapters, and connect one to DMZ and one to MGMT
* Now open up pfsense > select 1 > and set opt1 and opt 2 to vmx2 and vmx3
* select 2 > opt1(3) > > no to dhcp > 10.0.18.2 > 24 > next and no to everything else. repeat with opt2, replace 18.2 with 19.2
### Web01 Setup
 Now we are going to create the rocky linux VM. 
* begin by going to rockylinux.org and downloading the 9.6 minimal installation
* then on ESXI, create a new VM > name it Web01-leo > 2 cpu, 8gb ram, 60gb storage > DMZ Network, rocky ISO   
turn on vm and begin setup 
* create user and set root password
* select disk, then select begin installation 
after reboot, we will begin to setup the network 
* enter `nmtui` > edit connection > ens192 > ipv4 configuration to manual > enter the following: 
<img width="657" height="215" alt="image" src="https://github.com/user-attachments/assets/e3a3b07a-ece2-44da-b63b-8e3ea940f64e" /

* exit until edit hostname, then enter web01-leo
* now restart your network with ```systemctl restart NetworkMananger```

Now we will install Apache and set up a simple webserver
```
   sudo dnf update -y
   sudo dnf install httpd -y
   
   
   sudo systemctl start httpd
   sudo systemctl enable httpd
   
   sudo firewall-cmd --permanent --add-service=http
   sudo firewall-cmd --permanent --add-service=https
   sudo firewall-cmd --reload
```
* finally run  echo ```<h1>Web01-leo- DMZ Server</h1>" | sudo tee /var/www/html/index.html```  to create a landing page. 

### Firewall Rule configuration
* begin by going to 10.0.17.2 on mgmt 
* go to firewall > rules > DMZ

Create a Rule that blocks traffic from DMZ to lan with the following settings: 
* Action: Block
* Interface: OPT1(DMZ)
* Source: OPT1 net
* Destination: LAN net   
 
Next, create a rule to block DMZ to MGMT  
* Action: Block  
* Interface: OPT1(DMZ)
* Source: OPT1
* Destination: LAN net   

A rule to allow web traffic to DMZ
* Action: Pass
* Interface:OPT!(DMZ)
* Address Family & Protocol: IPV4 > TCP/UDP
* Source: any
* Destination: OPT1 address, Port range 80-443

Now go to MGMT(OPT2) and add the following rule: 
* Action: Pass
* interface: OPT2
* Protocol: any
* Source: OPT2 net
* Destination: OPT1 Net
 
Add a rule that allows LAN to DMZ: 
* Action: Pass
* Interface: LAN
* Source: LAN net
* Destination: DMZ net

Add a rule that allows MGMT to the internet:
* Action: Pass
* IPV4 TCP/UDP
* Interface: MGMT
* Source: OPT2
* Destination: any   

Add a rule that allows MGMT to ping:
* Action: Pass
* IPV4 ICMP 
* Interface: MGMT
* Source: OPT2
* Destination: any 













