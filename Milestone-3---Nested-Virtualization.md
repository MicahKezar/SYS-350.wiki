# Part 1 - Nested Virtualization

## Step 1 - DNS Entries
First thing we need to do is create 3 DNS records for nested1, nested2, and nested3. You can do this through PowerShell or the GUI. For simplicity, I'm just going to use the GUI.

To check to see if they were successfully added, we can run `Get-DnsServerResourceRecord -ZoneName yourname.local -RRType A`

This will be our first deliverable.

### Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/02165210-2c52-4a83-af0c-687128bcfa93)

## Step 2 - ESXi Auto-Start
Now we get to set up Auto-Start. Log in to the ESXi host. For your VM's, go to Actions, Autostart, and enable them. Make sure it's in the correct order. Now, go to Host, Manage, and enable Autostart for the host. Double check and make sure the VM's are in the correct order.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/92784b02-5829-4907-9f00-e1d0ae26aea4)

## Step 3 - Three ESXi Virtual Appliances



