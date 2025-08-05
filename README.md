# Apple Silicon Emulation
Thanks for stopping by! This page was suggested after taking some x86_64 VMs and getting them running on an Apple M1 laptop. 
The context for this is taking VMware virtual machine files (.ova) and inserting them into a virtualization framework that can perform emulation (vs virtualization).

## What You Need
In order to get started, the following tools were used in order to achieve this:
1. An Apple Silicon powered Mac
2. MacPorts OR Homebrew
3. QEMU
4. UTM virtualization software

## Tool Installation Process
1. Install MacPorts or Homebrew
   - Decide which tool you would like to use for installing QEMU. There are advantages and disadvantages to both.
2. Use tool from #1 to install QEMU utils
   - If MacPorts: sudo port install qemu
   - If Homebrew: brew install qemu
3. Download and Install UTM for macOS

## Conversion Process
1. Extract the .ova VM into its component parts.
   - tar -xvf vmName.ova
2. Use QEMU to convert some of the newly expanded files
   - Convert the VM file: qemu-img -convert O qcow2 vmName.ovf vmName.qcow2
   - Convert the VM drive file: qemu-img -convert O qcow2 vmName-disk1.vmdk vmName-disk1.qcow2
3. Create new VM
