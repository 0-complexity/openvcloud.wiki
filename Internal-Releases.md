#2.1.0b17

## Manual update steps.
Follow regular install procedure followed by

on ovc_git
```
find -name '*.hrd' -exec sed -i 's/0b16/0b17/g' {} \;
ays install -n ms1_frontend -r -tt node.ssh -tn ovc_master
```

#2.1.0b16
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