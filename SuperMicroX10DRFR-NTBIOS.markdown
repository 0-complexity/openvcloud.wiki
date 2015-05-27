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

## 