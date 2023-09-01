# Installing Pfsense
The ESXi setup is done, so the next step is to create and configure 2 new hosts. This will be a firewall and management device. Here are the steps I took to configure both of these VM's

## Pfsense
Within VMware ESXi, I created a new VM. The following steps were needed:

* ESXi6.5 Compatability
* Other FreeBSD (64-bit)
* put on datastore2
* 2GiB RAM
* THIN provision the disk

Now that we have that configured, we can continue with a few more configurations.
* 2 Network Cards (1 on VM Network, 2 on 350-Internal)
* CD Points to pfSense ISO file

## Configure Pfsense
Now that the installation is out of the way, we have to configure Pfsense. 

Set the WAN to vmx0 and the LAN to vmx1.
Configure the IP's for WAN and LAN appropriately.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/432110b8-1530-462d-8037-2188e6f33255)
