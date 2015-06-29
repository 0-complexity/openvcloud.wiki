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
#### Identity
#### DCPM
#### Proxy
### CPU/Storage nodes
#### OS
#### Partitionning
#### OpenvStorage
#### CPU Node