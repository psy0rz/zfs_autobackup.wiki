rsync.net has accounts with actual full ZFS support. Since its basically a VM with full root access, you can use all the features you need

This tutorial will show you how to use it.

## Setup ssh keys

To make sure your server can login via ssh automaticly:

```console
[root@pve1 ~]# ssh-copy-id root@xxxxx.rsync.net
...
Password for root@xxxxx.rsync.net:

Number of key(s) added: 1
...
```

## Find your target

Login to findout the name of the pool you want to use. (rsync.net created it for you)

```console
[root@pve1 ~]# ssh root@xxxxx.rsync.net
Last login: Thu Jan 13 23:25:48 2022 from ....
FreeBSD 12.2-RELEASE-p3 GENERIC 

Welcome to FreeBSD!

...
root@zh2040b:~ # zfs list
NAME    USED  AVAIL     REFER  MOUNTPOINT
data1   480K  1.04T       96K  /mnt/data1

```

So your target could be data1. (or you can create a dataset like data1/pve1 if you like)

## Select filesystems

Select the filesystems that your want to backup:

```console
[root@pve1 ~]# zfs set autobackup:rsync=true rpool/data/subvol-111-disk-0
```

