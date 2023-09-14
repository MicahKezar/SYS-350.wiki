# Step 1: Add Server 19 and VCSA ISOs to DataStore 2
Enable SSH on your ESXi, then SSH into your ESXi from MGMT. 

Use wget to download the Windows Server 2019 and VCSA Server. (http://192.168.7.240/isos OR http://192.168.7.241/isos)

## Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/6c571126-d0d0-4214-863b-b1537c22ca04)

# Step 2: Setting up AD01

* In vCenter, allocate 2 CPUs and 6-8GB of RAM
* Start the Build on VMNetwork, getting a DHCP IP from Joyce
* ctr+shift+F3 at admin password screen 
* Put sysprep window to side and open Powershell
* Use sconfig to fully update the system until there are no more Recommended updates available. (Run this multiple times.)
* Set Updates to Manual once complete
* Set timezone to Eastern Standard Time

