# Task 1: NFS File Share on Host

Go to vSphere > Inventory, and select your SYS-350 host. Go to storage and add Datastore.
- Select NFS
- NFS 4.1
- NFS Server: 192.168.7.240
- Folder: /var/nfs/share
- No Kerberos
- Name the datastore (SuperX-NFS-Shared)

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/d47e950a-69d6-40ad-a1d8-9d4cbca11ded)

### Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/bb39c150-e81d-417d-9609-cdcb9d75a525)

Now we can add a file to our new shared datastore.

## Deliverable 2:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/248acc95-ade4-4a4d-96db-81cda03f5ac5)

# Task 2: Another NFS Datastore for VMs
Create another Datastore called SuperX-NFS-VMs. Now we can create our Rocky VM from Template to the new VM Datastore.

### Deliverable 3 & 3.5
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/0ec740e6-485e-4598-90f7-ea2d7f95bcbf)

# Part 2: Roles
Create an rbac folder with folders for three users (alice, bob, and charlie.) Then create a shared-vms folder. 

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/0d9cc571-aa83-426e-acf2-f96504d00b98)

Now we need to create 3 AD-Users for alice, bob, and charlie.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/02178bbe-cc36-4163-806b-f300de8428d0)

Now that that's done, we can create 2 AD Groups (sys350-power-user, sys350-restricted-user)

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/a4a26f2a-725b-413f-a115-40dead836124)

You can now create and assign permissions in vCenter using the AD Group names. 

### Deliverable 4:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/ab581c99-5282-4910-804a-750fa7c88dc7)

### Deliverable 5:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/47bc535a-64cf-403b-9f66-a5d6474dcc72)

