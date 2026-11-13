# Checking backups with zfs-check

zfs-check is part of zfs-autobackup v3.2 and higher.

## What does it do?

zfs-check makes checksum streams of ZFS datasets. You can also use it on normal block devices and files.

It is like `sha1sum`, but it makes one SHA1 hash per **chunk** of data. Thus, you can use it on very large datasets, and you can check only a part of the data.

## Why?

ZFS has full checksums. But some ZFS bugs can corrupt data during `zfs send`/`zfs recv`. For example: [#12762](https://github.com/openzfs/zfs/issues/12762) and [#6224](https://github.com/openzfs/zfs/issues/6224). The checksums are then correct, but for the corrupt data.

zfs-check compares the real data of two datasets.

## How to use it?

On a directory:

```shell
[root@pve1 ~]# zfs-check /bin --verbose |head -20
  zfs-check v3.2-alpha2 - (c)2022 E.H.Eefting (edwin@datux.nl)
  
  Target               : /bin
  Block size           : 4096 bytes
  Block count          : 25600
  Effective chunk size : 104857600 bytes
  Skip chunk count     : 0 (checks 100.00% of data)
  
smbtree	0	cec00f01df1064a98640e01b50c4030259c655bc
ls	0	605d772c98dd91c4df9a9200e63c5edf10cff4ce
cifsdd	0	11348b768b5f14234863c02392dcbe749d34bf91
...
```

Each line has the file, the chunk number and the checksum. The default chunk size is 100 MB, so these small files have only chunk `0`.

### Comparing with --check

Use the output as input for a second zfs-check with `--check`:

```shell
[root@pve1 ~]# zfs-check /bin > checksums
[root@pve1 ~]# zfs-check /bin --check checksums
aa-enabled: Chunk 0 failed: c2a2be25e6c3a5d89005028ea37a61771489710a c2a2be25e6c3a5d89005028ea37a61771489710f
```

zfs-check shows the expected checksum and the real checksum of each chunk that fails.

## Using it on ZFS snapshots

You can give a snapshot of a volume or a filesystem. zfs-check mounts it and checks it. Use `--debug` to see how it does this.

On a ZFS volume, each line has the chunk number and the checksum:

```
[root@pve1 ~]# zfs-check rpool/data/vm-101-disk-0@kantoor_offsite-20220308020453 
0	87a193d73a27aceb38334eca51d180493c9a2348
1	92559a75e61b021e6a3a351a6b241d7440b79d55
...
```

On a ZFS filesystem, each line has the file, the chunk number and the checksum:

```
[root@pve1 ~]# zfs-check rpool/data/subvol-104-disk-0@kantoor_offsite-20220308020453 
run/resolvconf/resolv.conf	0	c3f9736e9af7bd0885578859a50b205c8fa5fc8e
run/samba/names.tdb	0	3dddf16c3899dcf79c0beb636520cc58c86c4ef2
...
```

## Using it to compare a remote and local ZFS dataset

Use an SSH pipe:

```shell
[root@pve1 ~]# zfs-check rpool/data/vm-101-disk-0@offsite-20220308020453 | ssh backupserver1 "zfs-check backup/pve1/rpool/data/vm-101-disk-0@offsite-20220308020453 --check"
```

## Only checking a small sample of the total data

`--skip N` checks one chunk and then skips N chunks. For example, `--skip 9` checks 10% of the data:

```shell
[root@pve1 ~]# zfs-check rpool/data/vm-101-disk-0@offsite-20220308020453 --skip 9 --verbose
  ...
  Skip chunk count     : 9 (checks 10.00% of data)
  
0	87a193d73a27aceb38334eca51d180493c9a2348
10	2c2ceccb5ec5574f791d45b63c940cff20550f9a
20	2c2ceccb5ec5574f791d45b63c940cff20550f9a
30	6fdee2a737a0b4db519a70dc2ecd765a90a10bce
```

* Usually you use `--skip` on the side that makes the checksums.
* You can also use it on the side that checks. It then skips checksums. This is useful if you have a full list of checksums, but want to check only a sample.
* **Do not use `--skip` on the two sides.** The skips then multiply. For example: `--skip 9` on the two sides checks only 1% of the data.

## Using it automaticly with zfs-autoverify

**Work in progress.** zfs-autoverify will use zfs-check to verify your zfs-autobackup backups automatically.
