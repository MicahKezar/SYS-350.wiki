# Task 1: Prepare USB Installer
First things first, we have to download our xubuntu-22.04 iso from our given datastore. Next, we need to use RUFUS to burn the iso into a USB drive to make it a bootable drive. 

# Task 2: Prepare Super for installation
Once we have our bootable drive, we can go ahead and install our Xubuntu on our Super Server. 

## Steps Required:
- Work with Instructors to get IPMI IP address
- Acquire IPMI password from sticker on front of Super
- Update instructors with password info so it can be recorded
- Connect USB to Super
- Connect to super via IPMI
- Launch iKVM

Once all of this is finished, we can go ahead and install Xubuntu.

# Task 3: Install Xubuntu on Super
Reboot Super and press F11 to get to the Boot Menu. Boot from our new USB drive with Xubuntu. Install (DON'T UPGRADE). Configure the networking to the CORRECT addresses. Lastly, install Chrome Remote Desktop. 

### Deliverable 1
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/c8728650-b59a-42c3-bf1d-d8e06e8cbf8f)

# Task 4: Install OpenStack
Now we have to install OpenStack. To do this, follow these commands.

```
sudo snap install microstack --devmode --beta    # Install MicroStack from the beta channel
sudo microstack init --auto --control    # Initialize MicroStack
```

# Task 5: Accessing OpenStack
Now we can access our cloud via the Web GUI at http://10.20.20.1

To get the password for the MicroStack, type:

```
sudo snap get microstack config.credentials.keystone-password
```

The Default User is Admin.

## Launch Our First OpenStack Instance
```
microstack launch cirros --name test
```

Running this command will give you the information needed to SSH into our new OpenStack Instance.

It should look something like this:
```
ssh -i /home/ubuntu/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.xx
```

Once you're SSH'ed in, you can start running commands. 

### Deliverable 2
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/57f57973-6f60-462d-a2b2-fe19dee4073f)

# Reflection
Overall, this assignment was very straightforward. We ran into zero issues (which we are very thankful for.) The only "trouble" we had was our Xubuntu stuck on loading. Little did we know, our window wasn't fullscreened, and the "Press Enter to Continue" was hiding. Besides that though, the rest of the lab was smooth sailing. 
