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
![bootstrap](http://www.plantuml.com/plantuml/img/VPB1IiGm54Nt-Of7NIkudOKCpafnG0G_8Cqysq2QPDvxqNw-IThETAJOLIdtdfvBicVH96bmIeaLXt1u_mGVJWY6K8iD7hG_GHk2i92ErdUg3ICq1sVH2xXWQgg1kpVRzVBi4Yfj912Oc2f8SqxFr4PXfOqJv1YaH-BUniTcRWsQ1QcMZjFhRKyd2JuDBP9QVd3_jBHsy87dX2pWyQS8t4vHSomNbkuEk92j_meqJ7ixNQJoK6Wrzy26R1JLKKXn_GLmH9Cg5lApahcoEvJ9OCN_cxwehqIa9hcCNZbVadKFres5yi152kdR6joSI2Y9_FKGbqrR5ZEx82LvZswJ-EBplN4ENjCGsMY7_wPcDrRxF2ZVjLy0)  
[edit image](http://www.planttext.com/planttext?text=VPB1IiGm54Nt-Of7NIkudOKCpafnG0G_8Cqysq2QPDvxqNw-IThETAJOLIdtdfvBicVH96bmIeaLXt1u_mGVJWY6K8iD7hG_GHk2i92ErdUg3ICq1sVH2xXWQgg1kpVRzVBi4Yfj912Oc2f8SqxFr4PXfOqJv1YaH-BUniTcRWsQ1QcMZjFhRKyd2JuDBP9QVd3_jBHsy87dX2pWyQS8t4vHSomNbkuEk92j_meqJ7ixNQJoK6Wrzy26R1JLKKXn_GLmH9Cg5lApahcoEvJ9OCN_cxwehqIa9hcCNZbVadKFres5yi152kdR6joSI2Y9_FKGbqrR5ZEx82LvZswJ-EBplN4ENjCGsMY7_wPcDrRxF2ZVjLy0)

when user want to had a node it make POST request on the service and send the required information (login, passwd, public key).
The management environment then create a new node.ssh service, choose a port on which the reverse ssh connection will connect to and generate the bash script for the new cpu node.

The script will then initiate autossh connection to management environment. Make sure the connection restart in case of failure

Once the connection to the management environment is done, the installation of the node is done remotely. To do so, we use @ys and its capability to manage remote node using [node.ssh service](https://github.com/Jumpscale/ays_jumpscale7/tree/master/_ays/node.ssh)
The service to install a new node is called [cb_cpunode_aio](https://git.aydo.com/0-complexity/openvcloud_ays/tree/master/cb_cpunode_aio) (cloudbroker cpu node all in one).  
For the time being, only the node.ssh service is installed, not the cb_cpunode_aio cause we still have issue installing this service remotely with @ys.
