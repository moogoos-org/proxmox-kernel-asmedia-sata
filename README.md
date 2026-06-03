# proxmox-kernel-asmedia-sata

This is a release repo that contains weekly builds of the proxmox kernel for support of the following ASMEDIA controllers.

Currently:

 - 1164 ASMEDIA has default support upstream
 - 1064 has custom support in this kernel
 - 1166 has custom support in this kernel

If you would like additional support please open an issue. I am not an employee of Proxmox or a kernel developer. This was created for my own needs and shared for those that would need it. Use at your own risk.

To install this kernel, 

Download a release bundle onto your proxmox host using whatever tool you like.   

untar the release bundle:

```
tar -xvf proxmox-kernel-7.0.6.tar.gz
```
enter the directory
```
cd
```

install all 8 packages:
```
dpkg -i proxmox-kernel-*.deb   
```

You may and probably will, have a conflict with the existing kernel. Remove the conflicts and the existing kernel. You can remove the existing kernel like so:   

```
apt-get remove proxmox-kernel-7.0.6-2-pve-signed   
```

pin the kernel so it sticks after further updates. You should be aware of this so you don't get too far behind.   

```
proxmox-boot-tool kernel pin 7.0.6-2-pveproxmox-boot-tool kernel pin 7.0.6-2-pve
```
