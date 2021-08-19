# Get started

All code for the AIS and other applications that we have in THS Armada can be found here on our Github. When we develop the AIS, the main testing environment is on your own computer. To have a local version of the AIS you want to run it within a virtual machine. This document contains information on how to set up your local AIS.


## Setup virtual environment and local AIS
### Windows
1. Download and install [Vagrant](https://www.vagrantup.com/downloads) and [VirtualBox](https://www.virtualbox.org/). <br />
2. Activate **Vt-x** in [BIOS](https://en.wikipedia.org/wiki/BIOS)<br />
3. Go to _Control panel_ **>** _Program and functions_ **>** _Activate/Deactivate Windows functions_:<br />
   • disable **Hyper-V**<br />
   • enable **Windows Hypervisor Platform**

### Ubuntu
1. Download and install:<br />
   • Vagrant
   ```
   curl -fsSL https://apt.releases.hashicorp.com/gpg | sudo apt-key add -
   sudo apt-add-repository "deb [arch=amd64] https://apt.releases.hashicorp.com $(lsb_release -cs) main"
   sudo apt-get update && sudo apt-get install vagrant
   ```
   • VirtualBox
   ```
   wget -q https://www.virtualbox.org/download/oracle_vbox_2016.asc -O- | sudo apt-key add -
   wget -q https://www.virtualbox.org/download/oracle_vbox.asc -O- | sudo apt-key add -
   sudo apt-get update && sudo apt-get install virtualbox-6.1
   ```

### Mac


