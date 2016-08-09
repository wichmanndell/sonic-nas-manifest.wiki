The SONiC Virtual Machine (VM) executable is an automated tool that allows for rapid setup and running of a SONiC VM instance.

##Prerequisite — All Host Platforms
* Install [Virtual Box](https://www.virtualbox.org) and ensure the installed directory is added to the PATH

##Prerequisite — Microsoft Windows Host Only
* Install [OpenSSH](https://winscp.net/eng/docs/guide_windows_openssh_server), and ensure the installed directory is added to the PATH
* Install [pscp](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html), and ensure the installed directory is added to the PATH

##Create VM
**1**. Download the the SONiC VM tool for your specific host platform:
 * Windows Host — [vm.exe](https://dell-networking.bintray.com/sonic-images/VM-tools/1.0/vm.exe)
 * Linux (Ubuntu) Host — [lvm](https://dell-networking.bintray.com/sonic-images/VM-tools/1.0/lvm)
 * Mac OS X Host — [mvm](https://dell-networking.bintray.com/sonic-images/VM-tools/1.0/mvm)

**2**. Copy the host specific executable to a local directory.

**3**. Create a new VM with the GUI terminal session.

    vm.exe --create <vm_name>:gui

**4**. Delete all existing VMs.

    vm.exe --clean

Use `vm.exe --help` to view all available options.