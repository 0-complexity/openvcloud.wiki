# OpenVCloud deployement procedure

Steps :
1. Management environment installation
2. Box Node bootstrap
2. Box Node installation

## 1. Management environment
### Installation
- installation is done on an encrypted file system
- We need a script that install the full management node in one go with AYS.
- Installation on MS1 node  
- This scrip is run on the two management nodes to have same environment on both side.
- AYS config repo is located inside these management nodes.
 - use rsync or git  (?) to keep both config repo synced
- Firewall configuration to only allow cpu nodes to access

### DNS :
- managed by AYS  
- customer_{name}.cloud.aydo.com

## 2. Box Node
### Bootstrap
![bootstrap](http://www.plantuml.com/plantuml/img/VP5DQWCn34RtFeMOhbFeDeiIcbLB0w7G0tWSaJ5eP4UIsno_Cuw7912wC_XzJtyRDIzMHdBEeX72TlyDd0u8GT1RJ0oU3z2dP6hYS-IZwzCPkYr5P0DAeL8TF7t6us1lLD3vO4aWv595NYUwMJk7rNQ-I7R91XGTOdxfMchqQYWrjBiyxtE-ME8ozYXkAR1wNL9h-C9JGJLW_9qRk1_5DUmsKF-myZFxh3g0elp4W3VuKceDWbQ4hmi13HApFMockMUb5MQaXyPtdcv011zbp1eyuRzKwqtTPjh8TBS_)

when user want to had a node it make POST request on the service and send the required information (login, passwd, public key).
The management environment then create a new node.ssh service, choose a port on which the reverse ssh connection will connect to and generate the bash script for the new cpu node.

The script will then initiate autossh connection to management environment. Make sure the connection restart in case of failure

Once the connection to the management environment is done, the installation of the node is done remotely. To do so, we use @ys and its capability to manage remote node using [node.ssh service](https://github.com/Jumpscale/ays_jumpscale7/tree/master/_ays/node.ssh)
The service to install a new node is called [cb_cpunode_aio](https://git.aydo.com/0-complexity/openvcloud_ays/tree/master/cb_cpunode_aio) (cloudbroker cpu node all in one)
