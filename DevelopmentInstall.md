# How to do a Development Install

## Prerequisite 

* Host capable of running docker
* Kernel which contains openvswitch kvm and tun

### Create Master

```sh
cd /opt/code/github/0-complexity/openvcloud/scripts/dev/localnode/
./hostaddmaster
```

## Install JumpScale

```
sudo -s
#if ubuntu is in recent state & apt get update was done recently
export AYSBRANCH=master
export JSBRANCH=master
cd /tmp;rm -f install.sh;curl -k https://raw.githubusercontent.com/Jumpscale7/jumpscale_core7/master/install/install.sh > install.sh;bash install.sh
```

Edit /opt/jumpscale7/hrd/system/atyourservice.hrd

Add an empty line, then add the following

```
metadata.openvcloud             =
    branch:'master',
    url:'https://github.com/0-complexity/openvcloud_ays',
```

If you like using your ssh key change
`/opt/jumpscale7/hrd/system/whoami.hrd` to

```
email                          =

fullname                       =

git.login                      = ssh
git.passwd                     = ssh
```

## Install cb_master_aio

if you are using ssh key, add it to git.aydo and github then execute the following command

```
ays install -n cb_master_aio
root@ovc2:~# ays install -n cb_master_aio
WARNING: no system redis found (port 9999, needs to be installed as instance 'system').
Please provide value for param.rootpasswd of type str
: rooter
url OpenvStorage is hosted on eg: https://ovscustomer.demo.greenitglobe.com
: https://172.17.1.10 # IP of the cpu node LXC
url the gridportal is hosted on eg: https://customer.demo.greenitglobe.com
: http://172.17.0.2 # IP of the master LXC
url for the defense shield eg: https://defensecurtomer.demo.greenitglobe.com
: http://192.168.57.22 # IP of the master LXC
Environment name eg: demo [demo]: session # anything
MAILCLIENT: SMTP Server [smtp.mandrillapp.com]: 127.0.0.1
MAILCLIENT: SMTP Server port [587]: 25
MAILCLIENT: SMTP Server username
:
MAILCLIENT: SMTP Server password
:
MAILCLIENT: SMTP Server sender(can be empty.)
:
grid id: 321
```

Now we have a running master with host mongodb osis agentcontroller and portals
Your probably want to setup `postfix` (`apt-get install postfix`)

### Install cpu node

On the physical node locate `https://github.com/0-complexity/openvcloud/blob/master/scripts/dev/createdevs`
run it with the IP Address of the cpu node
This script will create loopback devices required for OVS to be configured. You need to run this each time you restart your LXC or physical machine.

```
bash createdevs 192.168.57.12
```

On the master node

```
mkdir -p /root/remote/{services,servicetemplates}
cd /root/remote
ays install -n sshkey
SSHKEY: private ssh key, leave empty if you want to generate one.:
(Enter answer over multiple lines, end by typing '.' (without the quotes) on an empty line)
.
Generating public/private dsa key pair.
Your identification has been saved in /tmp/id_dsa.
Your public key has been saved in /tmp/id_dsa.pub.
The key fingerprint is:
d4:82:dc:c6:42:d7:18:7b:e7:ea:9f:db:49:ab:dd:30 root@ovc2
The key's randomart image is:
```

Install JumpScale on the 2nd node using remote ays

```
ays install -n node.ssh -i node2
Machine  IP: 192.168.57.12
SSH port [22]:
login: root
password: rooter
instance name of the sshkey to use for connection to the node
: main
install jumpscale ?
 (y/n):y
shell to use during ssh session
 [/bin/bash -l -c]:
...
```

Now lets install openvstorage on this node

```
root@ovc2:~/remote# cd /opt/code/github/0-complexity/openvcloud/scripts/dev/local/
# bash preparenode
# bash installovs.sh
# ovs setup (choose all default) (local arakoon)
```

Now we configure it to be part of OVC

```
root@ovc2:~/remote# ays install -n cb_cpunode_aio_dev -tt node.ssh -tn node2
Enter gateway and address for backplane1:
(Enter answer over multiple lines, end by typing '.' (without the quotes) on an empty line)
address:192.168.57.12/24
gateway:192.168.57.254
.
Please provide value for netconfig.backplanes.backplane1.backplaneinterface of type str
: eth0
Please provide value for netconfig.vxbackend.ipaddr of type str
 [10.240.0.1/16]:
Please provide value for param.rootpasswd of type str
: rooter
Master node address: 192.168.57.22
grid id: 321
IP for gw_mgmt [10.199.0.2/22]:
Please provide value for vnc.url of type str
[novncenv.demo.greenitglobe.com] : http://192.168.57.12:8091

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
