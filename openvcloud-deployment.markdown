# OpenVCloud deployment procedure

Steps :
1. Management environment installation
2. Box Node bootstrap
2. Box Node installation 

## 1. Management environment
### Installation
- installation is done on an encrypted file system
- We need a script that install the full management node in one go with AYS.
- Installation on MS1 node  
- This scrip is run on the two management nodes to have identical environment on both side.
- AYS config repo is located inside these management nodes.
 - use rsync or git  (?) to [keep both config repo synced](https://youtrack.incubaid.com/issue/0C-74)
- Firewall configuration to only allow cpu nodes to access

### DNS :
- managed by AYS  
- customer_{name}.cloud.aydo.com

## 2. Box Node
### Bootstrap
Bootstrapping of a box node is done by downloading a bash script from management environment.
The script will then
- pull ssh key
- initiate autossh connection to management environment. Make sure the connection restart in case of failure
- to secure this procedure, management environment provide [web service](https://youtrack.incubaid.com/issue/0C-73) for box node bootstrap.  
when user want to had a node, web service generate an URL to the bootstrap script and a token.
the user download this script from the Box node, the web service check validity of token and allow download or not. (same flow as safekeeper cc Rob)

### Installation
- Once the box node has bootstrap. management environment has access to the node through AYS (node.ssh service)  
- Installation of cpunode service and configuration is done with AYS
