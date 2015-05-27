## X10DRFR NT BIOS
----

### you need to configure 2 BIOSes : the EFI Bios and the LSI Raid Controller bios

----

### EFI Bios

1) First, in CPU settings enable 
  * X2APIC
  * AES-NI
![IMG_20150527_133433](https://git.aydo.com/0-complexity/openvcloud/uploads/08c73e0de5d3f267111244056adf0ded/IMG_20150527_133433.jpg)

2) VT-D
  * in Advanced , enable VT-D

![IMG_20150527_133515](https://git.aydo.com/0-complexity/openvcloud/uploads/86cb2fadf6940e9af430eda8549ef3c6/IMG_20150527_133515.jpg)

3) in PCI CONFIG 
![IMG_20150527_133743](https://git.aydo.com/0-complexity/openvcloud/uploads/009914a1f57364aa9fee31148c8da1f4/IMG_20150527_133743.jpg)

Enable 'Above 4G Decoding'

![IMG_20150527_133718](https://git.aydo.com/0-complexity/openvcloud/uploads/c11f57e4dd82f3c422fa4a79f0a867e9/IMG_20150527_133718.jpg)

=======

## Configure LSI Raid Controller

----
  * Disable Spin downs

![IMG_20150527_132840](https://git.aydo.com/0-complexity/openvcloud/uploads/c8b021aa95486e01645d48c07f830dbc/IMG_20150527_132840.jpg)

  * Enable JBOD 

![IMG_20150527_132930](https://git.aydo.com/0-complexity/openvcloud/uploads/38093478e4359ce07d3e7d348d6f8e56/IMG_20150527_132930.jpg)

  * For all disks in 

![IMG_20150527_133053](https://git.aydo.com/0-complexity/openvcloud/uploads/d8441044337e984c6c3d493effeb506f/IMG_20150527_133053.jpg)

set mode to JBOD 

![IMG_20150527_133001](https://git.aydo.com/0-complexity/openvcloud/uploads/bc74427347f290095a2fa164080ae6b9/IMG_20150527_133001.jpg)

### to have resulting screen 

![IMG_20150527_133152](https://git.aydo.com/0-complexity/openvcloud/uploads/1fa5ef16f4f2fe51a218d79d37d08b74/IMG_20150527_133152.jpg)

and set BOOT device (the first ssd )


![IMG_20150527_133112](https://git.aydo.com/0-complexity/openvcloud/uploads/90f2a3b1a165461c8e6da5266e4f5598/IMG_20150527_133112.jpg)


----

## CONFIG boot Parameters in GRUB

edit /etc/default/grub

to have line 

```
GRUB_CMDLINE_LINUX_DEFAULT="pci=realloc intremap=no_x2apic_optout"

```

and issue 
```
update-grub
```

Reboot

