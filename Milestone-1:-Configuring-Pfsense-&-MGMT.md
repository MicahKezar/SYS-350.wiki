# Configuring Pfsense & MGMT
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