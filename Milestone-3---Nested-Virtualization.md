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
Download the OVA templates from the lab, and configure the templates in vSphere 3 times. This will be nested1, nested2, and nested3.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/868fc3a7-62c5-4ff1-8ae6-45491d84d29e)

We're not done here though. Power them on, and now we need to add them as hosts to the SEC-350 cluster. To do this, right click the cluster, and add hosts.

Sign in to the clusters, and run through the setup. This leads us directly into the second deliverable.

### Deliverable 2

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/7cf589da-f67a-40b7-aa14-48306224ade1)

# Part 2 - Templates (Convert VM to Template - then Clone)
## Step 1 - Configure DHCP on your 350-Internal Network
Choose whether or not you want to configure DHCP on AD or PfSense. I'm going to do PfSense. 

First things first, I have to log into the PfSense management. Once inside, go to Server -> DHCP Server -> LAN. Set your range to whatever you want. Configure your DNS servers, and configure your domain name. Save it, and DHCP is now working.
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/938ded6e-2fb6-4dfe-94c6-3c68f5612713)

## Step 2 - Create an Ubuntu VM

Go to the ESXi Client. Go to Datastore2, ISO's, and upload your Ubuntu ISO you downloaded. Configure the Virtual Machine. Make sure it's Thin Provisioned. Take a snapshot calling it base. 

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/183d9c7f-9625-4e62-8f2b-4ba9cee5c718)

Start the VM and install Ubuntu. This will take quite some time!

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/5f8652b8-acdc-4954-9e3a-6831d28d9699)


## Step 3 - Conversion of VM to Template

This step is where everything went wrong. This will be described more below.

After hours of troubleshooting, I am finally able to convert a VM to a Template, and create a VM from a Template. 

### Deliverable 3:

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/c608cfda-e1f5-442c-8490-d1c587093bb1)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/ee7b2193-9694-49bd-992f-cb306fbfeee7)

## Deliverable 4:

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/55add20d-809c-4e15-a85e-ce8ebc445bb4)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/6d38971b-5d55-4fab-953d-2a804c5fb263)

# Issues
There have been a lot of issues with this lab. Primarily relating to the Nested Datastores. We had a power outage briefly in 310, which caused my VMware Profile-Driven Storage Service to not work properly, thus rendering my Nested Datastores and creation of new VM's useless. 

To combat this issue, we messed around tremendously within the vCenter and ESXi CLI's trying to figure out how to get the Profile-Driven Storage Service to not get stuck in a Boot Loop. 

Such commands included:
`service-control --start sps`
`service-control --status sps`
`service-control --stop sps`

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/0b508563-bbe4-4c7e-863d-a7bdab784fce)


When viewing the logs, it just says the service is stopped or is in a starting state. It does not provide any information on why the service doesn't work. 

## Troubleshooting

A solution we came up with was to install a new instance of vCenter, and move my VM's over from the original vCenter.
As I was doing this though, I encountered another error in the 2nd vCenter Creation.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d1bbd37a-a3ef-4e47-aa33-f5bbeb9e6ca2)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/fdc13d35-c52d-4694-866c-60c6bcbe19b4)

After many hours of troubleshooting and having to redeploy my vCenter for a THIRD time, it finally works.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/c8391c47-b4c3-4392-ba49-14cc90421c38)

The biggest piece of evidence that shows my problem is resolved is right here:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/75fad1a4-d96a-4c29-aa90-5a388dc677a0)





