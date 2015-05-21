
| Disk | Size | Filesystem | Mount Point |
|------|------|------------|-------------|
|INTEL SSD 1 part1 | 500M | | uefi boot |
|INTEL SSD 1 part2 | 120G | BTRFS | / |
|INTEL SSD 1 part3 | 119.5G | ext4  | readcache |
|INTEL SSD 2 | 240G | ext4 | readcache |
|MICRON SSD part1 | 400G | ext4 | /mnt/cache1 (writecache) |
|MICRON SSD part2 | 400G | ext4 | /var/tmp (scrubbing) |
|HGST 1 | 3T | | ovs asd |
|HGST 2 | 3T | | ovs asd |
|HGST 3 | 3T | | ovs asd |
|HGST 4 | 3T | | ovs asd |
|HGST 5 | 3T | | ovs asd |
|HGST 6 | 3T | | ovs asd |

Command history:

hyperconverged02:
```
parted /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21 -s mklabel gpt
parted /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21 -s mkpart ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21 2MB 50%
parted /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21 -s mkpart ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21 50% 100%
mkfs.ext4 -q -E lazy_itable_init=0,lazy_journal_init=0 -O sparse_super /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21-part1 -L ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21
mkfs.ext4 -q -E lazy_itable_init=0,lazy_journal_init=0 -O sparse_super /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21-part2 -L ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21
mkdir /mnt/cache1
mkdir /var/tmp
echo /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21-part1  /mnt/cache1  ext4  defaults 0 0 >>/etc/fstab
echo /dev/disk/by-id/ata-Micron_M500DC_MTFDDAK800MBB_14490DFF7B21-part2  /var/tmp  ext4  defaults 0 0 >>/etc/fstab
mount /mnt/cache1
mount /var/tmp
```