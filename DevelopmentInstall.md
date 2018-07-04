# How to do a Development Install

## Prerequisite 

* Host capable of running docker
* Kernel which contains openvswitch kvm and tun
* [openvcloud repo](https://github.com/0-complexity/openvcloud) cloned at `/opt/code/github/0-complexity/openvcloud`

### Clone repo

```
mkdir -p /opt/code
sudo chown $USER /opt/code
mkdir -p /opt/code/github/0-complexity/
git clone git@github.com:0-complexity/openvcloud
```

### Create Master

Creating the master is just one simple script which will create docker container with IP `172.17.1.1`

```sh
/opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/hostaddmaster
...
New node was setup connect via 'ssh -A 172.17.1.1'
```

Continue inside the docker to install OpenvCloud master services.
When asked for SMTP Server password just hit enter.
```sh
ssh -A 172.17.1.1
/opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/masterinstall

MAILCLIENT: SMTP Server password           
:  
...

ays status
DOMAIN          NAME                 Instance   Prio Status   Ports                        
======================================================================                     
                                                                                           
jumpscale       redis                system        1 RUNNING  9999                         
jumpscale       mongodb              main          5 RUNNING  27017, 28017                 
jumpscale       osis                 main         10 RUNNING  5544                         
jumpscale       grafana              main         10 RUNNING  3000                         
jumpscale       portal               main         20 RUNNING  82                           
jumpscale       agentcontroller      main         20 RUNNING  4444                         
jumpscale       nginx                main         50 RUNNING                               
jumpscale       jsagent              main        100 RUNNING  4446                         
```
If all is running all is good

### Install cpu node

First we need to prepare the disks needed for OVS to work.

```
/opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/hostcreatedevs cpunode1
```
This will create loopdevices connected to backend files under `~/.cache/loopdevs/cpunode1*`

Let's create the cpunode container
```
/opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/hostaddnode
...
New node was setup connect via 'ssh -A 172.17.1.10'
```

Connect to the node and install OVS
```
ssh -A 172.17.1.10
/opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/nodeinstallovs
```

Let's configure OVS
```
ovs setup
+++++++++++++++++++++++++++++                                      
+++  Open vStorage Setup  +++                                      
+++++++++++++++++++++++++++++                                      
                                                                   
+++ Setting up connections +++                                     
                                                                   
                                                                   
+++ Collecting cluster information +++                             
                                                                   
Avahi installed                                                    
  [127.0.0.1] dbus already running                                 
  [127.0.0.1] avahi-daemon started                                 
No clusters found. Make a selection please:                        
    1: Create a new cluster                                        
    2: Join a cluster                                              
  Select Nr: 1                                                     
Select the public IP address of cpunode1. Make a selection please: 
    1: 10.199.0.1                                                  
    2: 10.240.0.1                                                  
    3: 172.17.1.10                                                 
  Select Nr: 3                                                     
Please enter the cluster name: mycluster                           
                                                                   
+++ Preparing node +++                                             
                                                                   
Setting up and exchanging SSH keys                                 
Updating hosts file                                                
                                                                   
+++ Setting up first node +++                                      
                                                                   
Setting up configuration management                                
Use an external cluster? (y/[n]):                                  
Setting up configuration Arakoon                                   
Enable RDMA? (y/[n]):                                              
Adding service watcher-config                                      
  [172.17.1.10] watcher-config started                             
Setting up Arakoon cluster ovsdb                                   
Adding services                                                    
Adding service volumerouter-consumer                               
Adding service scheduled-tasks                                     
Adding service watcher-framework                                   
Adding service webapp-api                                          
Adding service workers                                             
Build configuration files                                          
Setting up RabbitMQ                                                
Setting up Memcached                                               
Starting model services                                            
  [172.17.1.10] memcached started                                  
  [172.17.1.10] arakoon-ovsdb restarted                            
Start model migration

+++ Finalizing setup +++

Setting up Redis
  [172.17.1.10] redis-server started
Configuring/updating model
Updating configuration files
Starting services on 1st node
  [172.17.1.10] memcached already running
  [172.17.1.10] arakoon-ovsdb already running
  [172.17.1.10] rabbitmq-server started
  [172.17.1.10] rabbitmq-server restarted
  [172.17.1.10] watcher-framework started
  [172.17.1.10] watcher-config already running
Check ovs-workers

+++ Running "nodeinstallation - firstnode" hooks +++

Executing alba._add_base_configuration
Executing albanode.model_albanodes
  [172.17.1.10] support-agent started
Avahi installed
Announcing service
  [172.17.1.10] avahi-daemon restarted
First node complete

+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
+++  Open vStorage securely sends a minimal set of error, usage and health      +++
+++  information. This information is used to keep the quality and performance  +++
+++  of the code at the highest possible levels.                                +++
+++  Please refer to the documentation for more information.                    +++
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
+++  Setup complete.                                                 +++
+++  Point your browser to https://172.17.1.10 to use Open vStorage  +++
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++

A local ASD Manager was detected for which the setup will now be launched.

+++++++++++++++++++++++++++
+++  ASD Manager setup  +++
+++++++++++++++++++++++++++
- Verifying distribution
Select the public IP address to be used for the API. Make a selection please:
    1: 10.199.0.1
    2: 10.240.0.1
    3: 172.17.1.10
  Select Nr: 3
Select the port to be used for the API [8500]:
Select an IP address to be used for the ASDs or 'All' (All current and future interfaces: 0.0.0.0). Make a selection please:
    1: 10.199.0.1
    2: 10.240.0.1
    3: 172.17.1.10
    4: All
  Select Nr:  [4]: 3
Do you want to add another IP? (y/n): n
Select the port to be used for the ASDs [8600]:
- Starting watcher service
+++++++++++++++++++++++++++++++++++++
+++  ASD Manager setup completed  +++
+++++++++++++++++++++++++++++++++++++
```

Configure the vpool on OVS in their portal.

https://172.17.1.10

On your browser go to the ip address of the cpu node.

and login using admin:admin

![1](https://git.aydo.com/0-complexity/openvcloud/uploads/d1e409aaab31da436b15c43b156e3a52/1.png)

Configure the cache partition

![2](https://git.aydo.com/0-complexity/openvcloud/uploads/2ce3da0ca9bb54b49f138d177adb151a/2.png)

Configure the db partition

![3](https://git.aydo.com/0-complexity/openvcloud/uploads/c07584933fe23b0fecd89ef8f4a93e90/3.png)

Add a new vPool with type Distributed FS

![4](https://git.aydo.com/0-complexity/openvcloud/uploads/a2abf9864228af98cc9163d09e912bba/4.png)

![5](https://git.aydo.com/0-complexity/openvcloud/uploads/972456515f8536eb3087b18ea93d8ef3/5.png)

And then you can leave everything as it is.

And now you have the vPool

![6](https://git.aydo.com/0-complexity/openvcloud/uploads/a4ef347bb9b2ce633d1278e77ec1f671/6.png)


Install the node
```
/opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/nodeinstall
```


On the master node from /remote directory

Install the images.

```
ays install -n image_openwrt
```
