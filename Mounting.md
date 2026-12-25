## Mounting ZFS datasets

**Summary:** Always use `--clear-mountpoint`, unless you have a good reason not to.

When ZFS mounts a target dataset, it can change the parent dataset. The next backup then fails with one of these errors:

```
Target was changed after its latest snapshot. Use --destroy-changes to discard these changes.
cannot receive incremental stream: destination has been modified since most recent snapshot
```

If you then use `--destroy-changes`, ZFS removes the directory under a mounted dataset. `ls` does not show the mount point, but you can still use it. This is confusing.

Since v3.3, zfs-autobackup mounts datasets better, so you see this problem sooner. In older versions it usually occurred after a reboot or `zfs mount -a`.

## Possible causes

An example source pool:

```
dataset:         mounted at:
pool             /pool
pool/sub1        /pool/sub1
pool/sub1/sub2   /pool/sub1/sub2
```

You only select `pool` and `pool/sub1/sub2`. The target then is:

```
dataset:                mounted at:
backup/pool             /pool
backup/pool/sub1/sub2   /pool/sub1/sub2
```

`backup/pool/sub1` does not exist on the target. Thus, ZFS makes the directory `sub1/sub2` in the dataset `backup/pool` to mount `sub2`. This changes `backup/pool`.

## Solution

Use `--clear-mountpoint`. It sets `canmount=noauto` on new target datasets. To read the data, mount only the necessary dataset with `zfs mount`.

**This option also prevents boot problems when a target mount point conflicts with an existing mount point.**

### Fix the problem manually

If you forgot `--clear-mountpoint`, do these steps. This example uses the target `test_target1`.

1. Set `canmount=noauto` on all target datasets and unmount them:

   ```console
   # zfs list -H -oname -r test_target1|xargs zfs set canmount=noauto
   # zfs list -H -oname -r test_target1|xargs -n1 zfs umount
   ```

2. Run zfs-autobackup one time with `--destroy-changes` to remove the changes.

## Workarounds

If you cannot use `--clear-mountpoint`, these workarounds are possible. None of them is perfect.

* Make the necessary directories on the source.
* Always use `--destroy-changes`. This is not clean, and it causes problems with mount points.
* Set `readonly=on` on the target dataset. This prevents changes, but some datasets then cannot mount.
* Change the mount point of the target dataset manually, for example to `/mnt`.
