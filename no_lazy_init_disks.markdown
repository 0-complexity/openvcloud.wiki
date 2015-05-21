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