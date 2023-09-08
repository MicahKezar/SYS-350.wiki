# Milestone 1 - ESXi and Basic Networking
For this Milestone, we had to install VMWare ESXi 8 on the SuperMicro Server we were given, Configure the Data Stores, Creating our Virtual Network, and Configuring our Firewall and Management VM.

## Step 1 - Install ESXi on your SuperMicro Server
First things first, we need to access the iKVM of our SuperMicro Server. 

We need to log in using our cncs-sysadmin username, and the password that was emailed to us. (It would be very bold to document this password.)

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/88cab7dd-5ded-4149-81c4-212d0ff1cb2c)

Once we are in, we can go to the Remote Control tab on the top of the page, and then go to IKVM/HTML5

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/b6792889-1683-4502-aa41-875948ea99f9)

Launch the iKVM window. Here, we can go through the steps of booting to the ESXi 8 USB Stick. Now we can install ESXi 8.

Once the ESXi is done installing, all we need is to configure the management network (see the Network Assignments Sheet in the lab.) 

We should now be able to access the VMWare ESXi host via web browser. This is our first Deliverable.

## Step 2 - Configuration of Data Stores

### Deliverable 1:

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/c9c9e46f-843f-491b-bd57-5fc7e759a950)

Now that this is done, we can add two datastores within the ESXi Host. These will be called datastore1-superX and datastore2-superX.
On Datastore 2, create an ISO folder. Upload pfSense and xUbuntu to it.

### Deliverable 2
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d73c615c-7791-454d-b6f2-251c9ad8e50a)

## Step 3 - Creating an Internal Virtual Network

Now that we have our ISO's, we can create a vSwitch. 
Create the Internal Switch and add an Internal Portgroup:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/c9fd4497-eaf9-4d6e-8923-e0c936836f8c)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/677ee7d9-2409-4c58-a060-6b815abeb683)

Your vSwitch should now look something like this.

### Deliverable 3
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/64f4bd80-9846-4545-8e6f-84e3111430a1)

## Step 4 - Configuring your Firewall and Management System
The final step: We get to set up the pfSense and xUbuntu ISO's we downloaded. 

### pfSense
For pfSense, we need to make sure these following requirements are met:
* ESXi6.5 Compatability (You can export it later as an OVA if you want)
* Other FreeBSD (64-bit)
* put this on datastore2
* 2GB RAM
* THIN provision the disk
* 2 Network Cards. 1 on VM Network, 2 on 350-Internal. (If 350-Internal doesn't exist, you have to create it.)
* CD Points to pfSense ISO file

For the interfaces, set WAN and LAN accordingly to your VM interfaces, and assign them the proper IP's. Make sure not to run into any IP conflicts with your fellow classmates! That was a massive problem we encountered which lead to a lot of issues, haha. 

### xUbuntu
For xUbuntu, make sure the following requirements are met:
* 5GB RAM
* 2 CPU cores 
* 30GB Thin Disk
* Put it on VM Network for Installation
* Minimal Installation (Option in xUbuntu 20.10)

Put the VM on 350-internal for the network, and set the IP, Gateway, and DNS.

### Deliverable 4

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/9c931865-b1d0-4888-9996-c66ca84bd806)

## Reflection
Overall, Milestone 1 was kind of a blast. Getting back into the swing of things at the start of the semester has been tough, but refreshing up on my skills feels nice. The only "issue" I encountered was with the IP conflicts that our class had to endure with. 

I was not able to log in to my ESXi Host, but I was able to log in to my IPMI and my KVM. My ESXi kept saying incorrect login. My KVM showed I was pointing to the correct IP, so it was definitely the correct ESXi I was logging into. I even went ahead and changed my ESXi password within the KVM, (still using root as the username), and I still couldn't log in.
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/2902dda3-f5a5-4c46-a3a0-7df4a09b6e68)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/f6a7e61f-1d86-47ce-bed0-a77a40d7a8e4)
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d8adfde1-6991-4d60-9730-321c51a0454d)

However, something managed to fix when I was in class. It just miraculously worked. I don't have any idea why I couldn't get it to work in the first place, but all that I know is that it's working now. It was probably a result of the IP conflict we are fighting in class. I was just terrified that I forgot my password and had to start from scratch, haha. 