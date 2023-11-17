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

We need to download the following [VirtIO Drivers](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso) for our Ubuntu server:


