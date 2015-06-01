## OpenVStorage doc
http://doc.openvstorage.com/doc_openvstorage/KVM%20Installation#install-the-open-vstorage-software-on-all-storage-

## Enable root login
On cpu node, enable root login in ```/etc/ssh/sshd_config```
````
PermitRootLogin yes
````

## Disk layout for ovs setup
```
/mnt/bfs             :  device : DIR_ONLY            
/mnt/cache1          :  device : /dev/sdi (800 GB)    label : cache1     percentage : 100   ssd : True  type : writecache
/mnt/cache2          :  device : DIR_ONLY            
/var/tmp             :  device : DIR_ONLY 
```


## Select arakoon database mountpoint.

```
/mnt/cache1
```

