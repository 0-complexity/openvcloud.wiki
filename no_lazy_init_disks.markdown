## Prevent crashing nodes

- disable lazy initialisation of ext4 fs
- optimize parted partitions

```
--- /opt/alba-asdmanager/source/tools/disks.py.org      2015-05-21 13:05:34.726093329 +0400
+++ /opt/alba-asdmanager/source/tools/disks.py  2015-05-21 13:11:46.388341266 +0400
@@ -85,9 +85,9 @@
         print 'Preparing disk {0}/{1}'.format(disk, asd_id)
         Disks.locate(disk, start=False)
         check_output('umount /mnt/alba-asd/{0} || true'.format(asd_id), shell=True)
-        check_output('parted /dev/disk/by-id/{0} -s mklabel gpt'.format(disk), shell=True)
-        check_output('parted /dev/disk/by-id/{0} -s mkpart {0} 2MB 100%'.format(disk), shell=True)
-        check_output('mkfs.ext4 -q /dev/disk/by-id/{0}-part1 -L {0}'.format(disk), shell=True)
+        check_output('parted -a optimal /dev/disk/by-id/{0} -s mklabel gpt'.format(disk), shell=True)
+        check_output('parted -a optimal /dev/disk/by-id/{0} -s mkpart {0} 2MB 100%'.format(disk), shell=True)
+        check_output('mkfs.ext4 -q -E lazy_itable_init=0,lazy_journal_init=0 -O sparse_super /dev/disk/by-id/{0}-part1 -L {0}'.format(disk), shell=True)
         check_output('mkdir -p /mnt/alba-asd/{0}'.format(asd_id), shell=True)
         FSTab.add('/dev/disk/by-id/{0}-part1'.format(disk), '/mnt/alba-asd/{0}'.format(asd_id))
         check_output('mount /mnt/alba-asd/{0}'.format(asd_id), shell=True)
```

NOTE: creating the fs will take much longer, so you might run into timeouts...

### HARDWARE

```
$ lspci | grep SATA
00:11.4 SATA controller: Intel Corporation Wellsburg sSATA Controller [AHCI mode] (rev 05)
00:1f.2 SATA controller: Intel Corporation Wellsburg 6-Port SATA Controller [AHCI mode] (rev 05)
```

```
$ lsscsi
[0:0:0:0]    disk    ATA      HGST HUS724030AL AA70  /dev/sdb 
[0:0:1:0]    disk    ATA      HGST HUS724030AL A580  /dev/sdc 
[0:0:2:0]    disk    ATA      INTEL SSDSC2BB24 0370  /dev/sdd 
[0:0:3:0]    disk    ATA      HGST HUS724030AL A580  /dev/sde 
[0:0:4:0]    disk    ATA      HGST HUS724030AL AA70  /dev/sdf 
[0:0:5:0]    disk    ATA      INTEL SSDSC2BB24 0370  /dev/sdg 
[0:0:6:0]    disk    ATA      HGST HUS724030AL AA70  /dev/sdh 
[0:0:7:0]    disk    ATA      HGST HUS724030AL A580  /dev/sdi 
[5:0:0:0]    disk    ATA      Micron_M500DC_MT 0134  /dev/sda 
```

```
$ ls -l /sys/block/sd?
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sda -> ../devices/pci0000:00/0000:00:1f.2/ata5/host5/target5:0:0/5:0:0:0/block/sda
lrwxrwxrwx 1 root root 0 May 21 13:36 /sys/block/sdb -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:0/0:0:0:0/block/sdb
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sdc -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:1/0:0:1:0/block/sdc
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sdd -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:2/0:0:2:0/block/sdd
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sde -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:3/0:0:3:0/block/sde
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sdf -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:4/0:0:4:0/block/sdf
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sdg -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:5/0:0:5:0/block/sdg
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sdh -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:6/0:0:6:0/block/sdh
lrwxrwxrwx 1 root root 0 May 21 13:37 /sys/block/sdi -> ../devices/pci0000:00/0000:00:01.0/0000:01:00.0/host0/target0:0:7/0:0:7:0/block/sdi
```

So only sda is on the 6-Port SATA (00:1f.2) on this node (node4).