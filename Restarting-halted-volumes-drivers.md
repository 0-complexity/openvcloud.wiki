### You can restart the halted volumes by following the following procedure:

####First we need to get the volumedriver configuration file:-
```
      ps auxf | grep volumedriver | grep <insert the mountpoint - /mnt/data01>

root@stor-01:~# ps auxf | grep volumedriver | grep /mnt/data01
root      2442  1.6 12.2 72813976 32359316 ?   Ssl  Dec12  18:07 volumedriver_fs -f --config arakoon://config/ovs/vpools/84c4e84b-95cb-4f42-a91b-5de40bbf006f/hosts/data017sr5aJQcm8x2q8CY/config?ini=%2Fopt%2FOpenvStorage%2Fconfig%2Farakoon_cacc.ini --lock-file /opt/OpenvStorage/run/storagedriver_data01.lock --logrotation --mountpoint /mnt/data01 --logsink console: -o big_writes -o sync_read -o allow_other -o use_ino -o default_permissions -o uid=1001 -o gid=1001 -o umask=0002
```
- #####Get the owner of the halted volumes by using the script below:- 
>####Make sure you insert the correct config file and the volume_id's (volume_id's can be found in the healthcheck output)

- #####Open the 'ovs' shell

```
import volumedriver.storagerouter.storagerouterclient as src
import json
client = src.LocalStorageRouterClient("<insert the correct configuration file>")     (for example: arakoon://config/ovs/vpools/84c4e84b-95cb-4f42-a91b-5de40bbf006f/hosts/data017sr5aJQcm8x2q8CY/config?ini=%2Fopt%2FOpenvStorage%2Fconfig%2Farakoon_cacc.ini)
```
>####now make user you use the Halted Volumes in the same mount point you used above 

```
volumes = ['14b2bde8-d527-4bcf-a2dd-e915f9da516d', '3ebee31e-3991-4ce6-a37b-16f9ec64ab3a', '49622d85-00bf-47f5-aca4-52ca2dc749dd', '6ee52fc0-ae2c-474b-8afb-70e65bd79e7b', '71f6a7e9-4670-4944-be84-4a00bf386ed3', '9c6f5c38-2c65-45a3-8ef8-0cc48af778f1', 'aab1fdd3-9b03-481a-982f-edc1e2178f69', 'e6c668a1-c707-4641-b30d-e9a545079938', 'fc924bf1-e649-45cd-9b2c-d43614df6264']

j = json.loads(client.get_running_configuration())
vrouter_cluster_id = str(j["volume_router_cluster"]["vrouter_cluster_id"])
aras = [ src.ArakoonNodeConfig(str(n["node_id"]), str(n["host"]), int(n["port"])) for n in j["volume_registry"]["vregistry_arakoon_cluster_nodes"] ]
ara_cluster_id = str(j["volume_registry"]["vregistry_arakoon_cluster_id"])
oreg = src.ObjectRegistryClient(vrouter_cluster_id, ara_cluster_id, aras)
for volume in volumes:
    reg = oreg.find(volume)
    volnodeid = reg.node_id()
    creg = src.ClusterRegistry(vrouter_cluster_id, ara_cluster_id, aras)
    for node in creg.get_node_configs():
        if volnodeid == node.vrouter_id:
            print "#####"
            print "volume_owner_node_id => {0}".format(volnodeid)
            print "volume_id => {0}".format(reg.object_id())
            print "owner_ip => {0}".format(node.xmlrpc_host)
            print "#####"
```

####Now we have the owner nodes for the halted volumes

- **Get to the correct node (owner_ip)**
- **Open the 'ovs' shell**

- ####Start the volume by using the commands below. If there are some issues, please check the correct logfile and look for the volume_id you just tried to start. You will see some information on what went wrong.
```
import volumedriver.storagerouter.storagerouterclient as src
client = src.LocalStorageRouterClient("arakoon://config/ovs/vpools/84c4e84b-95cb-4f42-a91b-5de40bbf006f/hosts/data017sr5aJQcm8x2q8CY/config?ini=%2Fopt%2FOpenvStorage%2Fconfig%2Farakoon_cacc.ini")
client.restart_object("14b2bde8-d527-4bcf-a2dd-e915f9da516d", False)
```




