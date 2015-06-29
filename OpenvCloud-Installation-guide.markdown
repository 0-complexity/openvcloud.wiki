# OpenvCloud Installation Guide

- [architechture](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#architecture)
- [installation](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#installation)
 - [Mangement Cloudspace](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#mangement-cloudspace)
   - [Master](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#master)
   - [Identity](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#Identity)
   - [DCPM](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#DCPM)
   - [Proxy](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#Proxy)
 - [CPU/Storage node](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#cpu-storage-node)
  - [OS](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#OS)
  - [Partitionning](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#Partitionning)
  - [Kernel Update](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#Kernel-update)
  - [OpenvStorage](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#OpenvStorage)
  - [CPU Node](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#cpu-node)

## Architecture 
The current architecture of OpenvCloud is composed of
-  [1 cloudspace on MS1 with multiple VM](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#ms1-cloudspace)
- [multiple cpu/storage node](https://git.aydo.com/0-complexity/openvcloud/wikis/OpenvCloud-Installation-guide#cpu-storage-nodes)

### MS1 Cloudspace
Here is the different VM required:
- Master : Contains all the mountaintop/jumpscale components, see [cb_master_aio](https://git.aydo.com/0-complexity/openvcloud_ays/tree/master/cb_master_aio)
- Identity : Contains the oauth server used for single sign-in.
- DCPM : Contains DCPM and communicates with the ractivity PDU
- Proxy : Contains an nginx that proxy all the different component and do the SSL offloading.

### CPU/Storage Nodes
We use the [super micro F628R3-RC1BPT](http://www.supermicro.com/products/system/4U/F628/SYS-F628R3-RC1BPT_.cfm) as cpu and storage node.  
This server is composed of 4 nodes in one 4U chassis.
Each node is composed of 2 SSD and 6 HDD.  
On each nodes is installed :
- [OpenvStorage](https://www.openvstorage.com/)
- CPU node component of mountaintop, see [cb_cpunode_aio](https://git.aydo.com/0-complexity/openvcloud_ays/tree/master/cb_cpunode_aio)

## Installation
This chapter will guide you through all the steps to install a full OpenvCloud system.
### Mangement Cloudspace
#### Master
Create a new VM and install Jumpscale7 on it.
```sh
curl https://raw.githubusercontent.com/Jumpscale/jumpscale_core7/master/install/install_python_web.sh > /tmp/js7.sh && bash /tmp/js7.sh
```
Add the openvcloud domain to @ys  
edit `/opt/jumpscale7/hrd/system/atyourservice.hrd`
```
metadata.jumpscale             =
    url:'https://github.com/Jumpscale/ays_jumpscale7',
# add this domain
metadata.mothership1           =
    url:'https://git.aydo.com/0-complexity/openvcloud_ays',
```
finally install the cb_master_aio service
```
ays install -n cb_master_aio
Please provide value for param.publicip.gateway of type str
: 192.168.57.254 # gateway of the cloudscape
Please provide value for param.publicip.netmask of type str
: 255.255.255.0 # netmask of the cloudscape
Please provide value for param.publicip.start of type str
: 192.168.57.200
Please provide value for param.publicip.end of type str
: 192.168.57.240

Please provide value for mothership1.cloudbroker.defense_proxy of type str
: http://192.168.57.7/ # ip of the vm in the cloudspace
Please provide value for cloudbroker.portalurl of type str
: http://192.168.57.7:82 # ip of the vm in the cloudspace
```
Let @ys install everything and you should be done with the master.
#### Identity
TODO
#### DCPM
TODO
#### Proxy
TODO
### CPU/Storage nodes
#### OS
Currently we only support ubuntu14.02.
#### Partitionning
During the installation, make sure to follow this disk layout  

| disk |  type     | size | mountpoint |
| ---- | ------    | ---- | ---------- |
| SSD1 | boot grub | 8MB  | none       | 
| SSD1 | none      | 20GB | none       |
| SSD1 | swap      | 4GB  | none       | 
| SSD1 | xfs       | all remaining space  | /mnt/cache2 | 
| SSD2 | boot grub | 8MB  | none       | 
| SSD2 | none      | 20GB | none       |
| SSD2 | swap      | 4GB  | none       | 
| SSD2 | xfs       | all remaining space  | /var/tmp | 

Then create a raid1 device on the two 20GB partition.

| disk  |  type     | size | mountpoint |
| ----- | --------- | ---- | ---------- |
| raid1 | btrfs     | 20GB | /          |

### Kernel Update
Once the installation of ubuntu is done, update the kernel.
OpenvCloud has been tested with v4.0.5  
you can download it from http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.0.5-wily/
```
wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.0.5-wily/linux-headers-4.0.5-040005-generic_4.0.5-040005.201506061639_amd64.deb
wget http://kernel.ubuntu.com/~kernel-ppa/mainline/v4.0.5-wily/linux-image-4.0.5-040005-generic_4.0.5-040005.201506061639_amd64.deb
dpkg -i linux*.deb
```
#### OpenvStorage
#### CPU Node