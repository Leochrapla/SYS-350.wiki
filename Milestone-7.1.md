## Linked Clone setup
### Ubuntu VM Creation
lets create a new Ubuntu VM, open Hyper-V
* New > Virtual Machine > Name Ubuntu01 > Gen 2 > 2048 MB ram > HYPERV-Wan > 20 GB Storage > Ubuntu-25.10 
* Before starting VM, right click Ubuntu01 > settings > security > turn off secureboot  
* start up the vm > next until account > name: leo > hostname: Ubuntu01 > Username: leo > set password 
* select install
after installation is complete, copy the following script and run it to setup the VM: [Script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh)  

