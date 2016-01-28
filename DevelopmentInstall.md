# How to do a Development Install

## Prerequisite 

* Host capable of running LXC
* Kernel which contains openvswitch kvm and tun

## Preperations on the host

```
sudo modprobe kvm
sudo modprobe openvswitch
sudo modprober tun
```

## Creating the containers

### Getting the template

```
sudo -i
cd /var/lib/lxc
wget http://192.168.20.21/Images/LXC/trusty.tar.gz
tar xf trusty.tar.gz
```

#### Validating the config

```
lxc.include = /usr/share/lxc/config/ubuntu.common.conf
# Container specific configuration
lxc.arch = amd64
# Network configuration
lxc.network.type = veth
lxc.network.flags = up
lxc.network.hwaddr = 00:16:3e:b5:eb:30
lxc.network.link = brlxc0 # replace with your brdige
#loop + loop partitions
lxc.cgroup.devices.allow = b 7:* rwm
lxc.cgroup.devices.allow = b 259:* rwm
lxc.rootfs = /var/lib/lxc/node1/rootfs
lxc.utsname = node1
lxc.mount = /var/lib/lxc/node1/fstab
```

## Starting the containers

lxc-clone -s plaintrusty ovc
lxc-clone -s plaintrusty node1


## Install JumpScale

```
sudo -s
#if ubuntu is in recent state & apt get update was done recently
export AYSBRANCH=7.0
export JSBRANCH=7.0
cd /tmp;rm -f install.sh;curl -k https://raw.githubusercontent.com/Jumpscale/jumpscale_core7/master/install/install.sh > install.sh;bash install.sh
```

Edit /opt/jumpscale7/hrd/system/atyourservice.hrd

Add

```
metadata.openvcloud             =
    branch:'2.0',
    url:'https://git.aydo.com/0-complexity/openvcloud_ays',
```

## Install cb_master_aio

```
ays install -n cb_master_aio
root@ovc2:~# ays install -n cb_master_aio
WARNING: no system redis found (port 9999, needs to be installed as instance 'system').
Please provide value for param.rootpasswd of type str
: rooter
Please provide value for param.publicip.gateway of type str
: 192.168.57.254 # gateway of your LXC network
Please provide value for param.publicip.netmask of type str
: 255.255.255.0 #netmask of your LXC network
Please provide value for param.publicip.start of type str
: 192.168.57.240 # range within the LXC network
Please provide value for param.publicip.end of type str
: 192.168.57.250 # range within the LXC network
url DCPM is hosted on (leave empty if no DCPM) eg: https://dcpmcustomer.demo.greenitglobe.com
:
url OpenvStorage is hosted on eg: https://ovscustomer.demo.greenitglobe.com
: https://192.168.57.12 # IP of the cpu node LXC
url the gridportal is hosted on eg: https://customer.demo.greenitglobe.com
: http://192.168.57.22 # IP of the master LXC
public url of the oauth server eg: https://environment.demo.greenitglobe.com
: http://192.168.57.22 # IP of the master LXC
url for the defense shield eg: https://defensecurtomer.demo.greenitglobe.com
: http://192.168.57.22 # IP of the master LXC
url for the safekeeper eg; https://safekeepercustomer.demo.greenitglobe.com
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


Now we have a running master with host mongodb osis agentcontroller and portals

## Install cpu node

On the physical node locate `https://git.aydo.com/0-complexity/openvcloud/blob/master/scripts/dev/createdevs`
run it with the ip of the cpu node
This script will create loopback devices required for OVS to be configured. You need to run this each time you restart your LXC or physical machine.

```
bash cratedevs 192.168.57.12
```

On the master node

```
mkdir -p /root/remote/{services,servicetemplates}
cd /root/remote
ays install -n sshkey
```

