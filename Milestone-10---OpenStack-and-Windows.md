## Install KVM based Virtual Machine Manager on OpenStack

First, we need to install our Virtual Machine Manager. 

```
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst virt-manager
sudo systemctl is-active libvirtd
```

Next, we want to add our super user to the libvirt group. This allows us to access the KVM environment. 
```
sudo usermod -aG libvirt super
```


### Deliverable 1:
![image](https://github.com/MicahKezar/SYS-350/assets/71364527/407df934-2f8b-441e-ba21-e28211b8007d)

## Image Creation

We need to download the following [VirtIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso) for our Ubuntu server. Once that's done, we need to download the Windows Server ISO from our class file server. 

### Build a new Windows Base Image
* 2 CPUs
* 4096MB of RAM
* Use the Raw Format
* Your disk should be 20-25 GiB.  If you get this wrong, you will be repeating this step.
* Make sure to change SATA Disk Bus to VirtIO
* The documentation has you add a second disk, this is optional
* Include a SATA CDROM device that points to your Server 2019 GUI ISO
* Add another SATA CDROM device that points to virtio-win.iso from the reference
* note, you can copy isos to /var/lib/libvirt/images and the virtual machine manager will have access to them.
* Make sure your NICs model is set to virtio
* Boot the system (remember it has two drives) to the installer iso.  You will need the virtio cdrom to install network and storage drivers
* using sconfig
* set time to est
* update the os fully (optional, as it takes forever)
* set updates to manual
* Follow the instructions on firewall rules and powershell execution policy
* install the virtio-win drivers (64 bit)
* install the virtio guest tools
* Install Chrome (this is to get around the unusable internet explorer)
* Install CloudBase Init (https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi)

### Import the Windows Server from KVM to OpenStack

To do this, first we need to copy over the Windows Server .qcow2 file.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/4fa6a454-debe-49a2-b154-a417b1ed1232)

This will take a while, so grab a coffee while you wait.

Now we can create the image from the qcow2 file using the OpenStack GUI.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/f772e2dc-0224-4e12-8da0-875c06723c2b)

Because of how "Stable" OpenStack is, we unfortunately have to do this from the command line. In a perfect world, the screenshot above would be perfectly fine to use when creating new images.

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/5dfd355a-fed8-4cd5-9e00-22bf2369d154)

![image](https://github.com/MicahKezar/SYS-350/assets/71364527/39f99a6d-eec1-44d3-9d77-c17c8d21cb21)
