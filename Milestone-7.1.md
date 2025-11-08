## Linked Clone setup
### Ubuntu VM Creation
lets create a new Ubuntu VM, open Hyper-V
* New > Virtual Machine > Name Ubuntu01 > Gen 2 > 2048 MB ram > HYPERV-Wan > 20 GB Storage > Ubuntu-25.10 
* Before starting VM, right click Ubuntu01 > settings > security > turn off secureboot  
* start up the vm > next until account > name: leo > hostname: Ubuntu01 > Username: leo > set password 
* select install
after installation is complete, copy the following script and run it to setup the VM: [Script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh)  
* I also went downloaded chrome for ease of future use  
now, power VM off, and take a snapshot  
now we are going to prepare it for cloning
* navigate to hyperV manager, right click Ubuntu01 > Edit Disk > Browse > find the VHDX drive > Properties > Read only  
we want it read only so that the base is not messed with. 

### Creating Child Disk
in the same HyperV manager, 
* right click > Edit disk, browse > find the VHDX drive and hit  select > Choose action: Convert > Dynamically Expanding
* Select Browse again, and name it sonofubuntu01.vhdx
* select finish, and wait for it to finish converting   
now we are going to create a new VM with the linked clone  
* select new > virtual Machine > name it sonofubuntu > give it 4 gb of ram > select existing hard drive > browse to sonofubuntu.vhdx > finish vm
* before starting it, disable secure boot!

Done!

## Automation  

### Powershell Commands
Start VM:  
` Stop-VM -Name "sonofubuntu" -Force `  
Stop VM:    
` Start-VM -Name "sonofubuntu" `  
Checkpoint VM:   
` Checkpoint-VM -Name "sonofubuntu" -SnapshotName "from cmd" `  
VM Network Change:   
` Conect-VMNetworkAdapter -VMName "sonofubuntu" -SwitchName "LAN-INTERNAL" `   

### New VM and Powershell Script
For my other OS, I chose Rocky9.6
I followed all the steps for ubuntu to create the vm, snapshot it and power it off. I nanmed it rockybase, username deployer
* once in, run `sudo dnf update -y` to update machine
* next, run ` sudo dnf clean all` and `history -c` before shutting vm down.
* take a snapshot!!  
This is the script i created in powershell: 
``` 
$BaseVMName = "rockybase"
$CloneName = "Rocky-Clone01"
$CloneVMPath = "C:\Users\Public\Documents\Hyper-V\Virtual Hard Disks"

$BaseVM = Get-VM -Name $BaseVMName
$BaseVHD = Get-VMHardDiskDrive -VMName $BaseVMName
$BaseVHDPath = $BaseVHD.Path

if ($BaseVHDPath -like "*.avhdx") {
    $VHD = Get-VHD -Path $BaseVHDPath
    $BaseVHDPath = $VHD.ParentPath
}

$DiffDiskPath = Join-Path -Path $CloneVMPath -ChildPath "$CloneName.vhdx"

New-VHD -Path $DiffDiskPath -ParentPath $BaseVHDPath -Differencing

New-VM -Name $CloneName -MemoryStartupBytes $BaseVM.MemoryStartup -Generation $BaseVM.Generation -VHDPath $DiffDiskPath

Set-VM -Name $CloneName -ProcessorCount $BaseVM.ProcessorCount

Add-VMNetworkAdapter -VMName $CloneName -SwitchName (Get-VMNetworkAdapter -VMName $BaseVMName).SwitchName

Write-Host "Linked clone '$CloneName' created successfully from '$BaseVMName'"
```
### Reflection:  
Automation in PowerShell compared to PyVimomi was both easier and harder at the same time. PyVimomi was easier for me initially because I have a much better understanding of Python, despite the steps and code required being much more complex. PowerShell proved to be a bit more challenging due to my unfamiliarity with the syntax, but it allowed for automation in a much more efficient manner, requiring fewer lines of code. 


