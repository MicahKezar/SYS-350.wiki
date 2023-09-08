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

Now that this is done, we can add two datastores within the ESXi Host. 

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d73c615c-7791-454d-b6f2-251c9ad8e50a)

## Step 3 - Creating an Internal Virtual Network

## Step 4 - Configuring your Firewall and Management System
