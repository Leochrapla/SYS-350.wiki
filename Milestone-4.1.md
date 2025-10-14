## Installing Pyvimomi, cloning Git
### Python, VS Code, and PyVimomi
* Navigate to a terminal and enter the following commands
```
sudo apt update
sudo apt install python3-pip -y
#stay on logged in user for the following:
pip3 install wheel
pip3 install pyvmomi
pip3install pyvim
#now vscode
sudo snap install code --classic
```
* Now open VS Code and log in to your GitHub
* clone your git with VS Code
At this point, I ran into an issue: my default browser was unbound, so it was unable to log me into GitHub when I opened it. I changed the default browser, and this fixed the issue. 

Now code your project 

## installing VMware tools

### Windows
on ESXI, right click
* guest OS > Install VMware tools
* login to the device > this pc > open the VMware tools installer 
* run through the installation, and then reboot
Done! 

### Linux
open a terminal   
* run `sudo apt update -y `
* after update, run `sudo apt install open-vm-tools` use `sudo apt install open-vm-tools-desktop` if on a desktop setting
* run `sudo reboot` to reboot the system
for rocky, change apt to dnf   
Done!

### Pfsense
Open your pfSense control panel on mgmt by going to http://10.0.17.2
* go to System > Package Manager > Avaliable packages
* search for VMware tools, and select Open VMware Tools, install   
Done!   
  
When I got to the Available Packages page, it said unable to load packages. To fix this, I went to my pfSense VM, opened a shell, and typed `certctl rehash`   

## Reflection: 

This project was definitely somewhat challenging for me. I struggled with the coding part because I am not an experienced coder. I have some Python experience, which made it a bit easier. The research was also difficult because it took some time to find the right information. However, the built-in copilot assistant was very helpful. I encountered some issues with the output of the VM list, but I was able to figure out how to tweak it so it was more readable. I also learned a lot about using breaks and "~~~" to improve the appearance of my code. I also ran into an issue logging into my VSCode, which I mentioned earlier. This took a while to fix. 


