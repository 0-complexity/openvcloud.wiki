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

```

Configure the vpool on OVS in their portal.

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


On the master node from /remote directory

Install the images.

```
ays install -n image_openwrt -tt node.ssh -tn node2
```

Install postfix so accounts send mail

```
apt-get  install postfix
```

Login to your portal with admin / rooter

have fun
