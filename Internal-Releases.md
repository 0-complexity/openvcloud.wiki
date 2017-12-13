This document will expire once [976](https://github.com/0-complexity/openvcloud/issues/976) is implemented
# 2.2.3 13/12/17 16:16 GMT+2
## Update jsagent hrd to start with systemd instead of tmux

Login to each node in the env and do the following
1. `ays stop -n jsagent`
2. open the `service.hrd` file `vim /opt/jumpscale7/hrd/apps/jumpscale__jsagent__main/service.hrd`
3. change this line `cmd:'jspython'` to be `/usr/local/bin/jspython`
4. change this line `startupmanager:'tmux',` to be `startupmanager:'upstart',`
5. `ays start -n jsagent`
6. make sure it is running in systemd with `systemctl status jsagent_main` on all nodes except for `ovcmaster` you can do `sv status jsagent_main` 
```

```
Verify all jobs `upgrade_2_2_1` on all cpunodes succeeeded.
This extra step will patch apparmor and protect existing routeros their external IP

# 2.2.1 25/11/17 13:01 GMT+2
Run normal update
Login to master
```
jsac exec -o greenitglobe -n upgrade_2_2_1 -r cpunode -e -q process 
```
Verify all jobs `upgrade_2_2_1` on all cpunodes succeeeded.
This extra step will patch apparmor and protect existing routeros their external IP

# 2.2.0 08/11/17 02:22 GMT+2
Run normal update
Login to controller and run
```
for node in cpu-{01..40}; do for vm in `ssh root@$node virsh list --name --all | grep vm`; do ssh root@$node virsh
 undefine $vm; done ; done
```
> Note
This will make all VMs their xmls volatile this is to prevent operations team to start a VM manually. Make sure to run it for all amount of cpu nodes


# 2.2.0 22/10/17 20:13 GMT+2

Run normal update  


# 2.1.7 25/09/17 09:05 GMT+2

Run normal update  
Login to ovc_master
```
rm -rf /opt/jumpscale7/apps/portals/main/base/CBGrid/.macros/wiki/storagenodes
ays restart -n portal
```


# 2.1.7 29/08/17 21:45 GMT+2

New stuff:
* Fixes in portforwards
* New routeros images
* disk.limitIO has more options than iops alone
* new api to run routeros script

Run normal update

Afterwards on git node in environment directory run
```
for node in `find -type d -name 'openvcloud__vfwnode__main'`; do
  node="$(echo "$(basename $(dirname $node))" | awk -F "__" '{print $3}')"
  ays execute -tt node.ssh -tn "$node" --cmd "ays install -n vfwnode -r"
done
```

# 2.1.7 22/02/17 15:06 GMT+2
Run normal update

Afterwards on master do:
`jspython /opt/code/github/0-complexity/openvcloud/scripts/migration/2017022_migraterouterosvlan.py`

# 2.1.7 19/02/17 16:42 GMT+2
Run normal update

Afterwards on master do:
```
mcl = j.clients.mongodb.getByInstance('main')
mcl.cloudbroker.vmachine.update({'type': None}, {'$set': {'type': 'VIRTUAL'}}, multi=True)
```
```
rm -rf /opt/code/github/jumpscale7/jumpscale_portal/apps/gridportal/base/Grid/.macros/wiki/jumpscripts
ln -s /opt/code/github/jumpscale7/jumpscale_portal/apps/portalbase/system/system__audits /opt/jumpscale7/apps/portals/portalbase/system/system__audits
ays restart -n portal
```


# 2.1.7 01/02/17 09:36 GMT+2
Run normal update

Afterwars on master do:
```
ays restart -n osis
jspython /opt/code/github/0-complexity/openvcloud/scripts/migration/migratenetworkids.py
[*] Add networkids for 666
```

# 2.1.6 12/12/16 15:45 GMT+2
Run normal update

Afterwars on storage master nodes do:
```
roles = j.application.config.getList('grid.node.roles')
roles.append('storagemaster')
j.application.config.set('grid.node.roles', roles)
j.atyourservice.get(name='jsagent', instance='main').restart()
```

# 2.1.5 03/11/16 11:13 GMT+4
Run normal update
Afterwards on master run

```
jspython /opt/code/github/0-complexity/openvcloud/scripts/migration/ids_dashes.py
```

# 2.1.5 24/10/16 17:31 GMT+2

Run normal update
Afterwards on master run

```python
mcl = j.clients.mongodb.getByInstance('main')
mcl.cloudbroker.image.update({'gid': None}, {'$set': {'gid': j.application.whoAmI.gid}}, multi=True)
mcl.libvirt.image.update({'gid': None}, {'$set': {'gid': j.application.whoAmI.gid}}, multi=True)
```


# 2.1.5 12/10/16 16:24 GMT+2

Run normal update
Afterwards on master run
```
jspython /opt/code/github/0-complexity/openvcloud/scripts/migration/migratepublicpools.py
```

# 2.1.5b3
## Before normal update
On git node

```
cd {envrepo}
jspython ../../0-complexity/openvcloud/scripts/update/update-ays.py --self --tag-js=7.1.5b3 --tag-ovc=2.1.5b3
ays install -n selfhealing_jumpscripts -tt node.ssh -tn ovc_master
```

## Nomral update.
Follow regular install procedure


# 2.1.0b17

## Manual update steps.
Follow regular install procedure followed by

on ovc_git
```
find -name '*.hrd' -exec sed -i 's/0b16/0b17/g' {} \;
ays install -n ms1_frontend -r -tt node.ssh -tn ovc_master
```

# 2.1.0b16
## Features
Exposes /vdc/ and /g8vdc/

## Manual update steps.
Follow regular install procedure followed by

on ovc_git
```
find -name '*.hrd' -exec sed -i 's/0b14/0b16/g' {} \;
ays install -n ms1_frontend -r -tt node.ssh -tn ovc_master
ays install -n g8vdc -tt node.ssh -tn ovc_master
```

On ovc_proxy
```
cd /opt/code/git/binary/openvcloud_ssloffloader/
git fetch origin 2.1:remotes/origin/2.1
git checkout -B 2.1 origin/2.1
cp /opt/code/git/binary/openvcloud_ssloffloader/ovc /opt/nginx/cfg/sites-enabled/ovc
ays configure -n ssloffloader
```

On ovc_master
```
sed -i "s/space = 'wiki_gcb'/space = 'vdc'/g" /opt/jumpscale7/hrd/apps/jumpscale__portal__main/service.hrd
ays restart -n portal
echo "scl = j.clients.osis.getNamespace('system'); scl.health.deleteSearch({'cmd': 'jumpscale_check_disks'})" | js
```

Install the controller : see [[Installation-of-a-controller-for-the-self-healing-system.]]