# Running custom commands before and after snapshotting

You can run commands before and after the snapshot to freeze databases for example, to make the on-disk data consistent before snapshotting.

## Method 1: Use snapshot mode

Its possible to use zfs-autobackup in snapshot-only mode. This way you can just create a script that contains the pre and post steps:
```console

#freeze stuff
some-freeze-command

#make snapshot
zfs-autobackup backup1

#unfreeze stuff
some-unfreeze-command

#make backup
zfs-autobackup backup1 --no-snapshot --ssh-target backupserver backups/db1


```

This has the disadvantage that you might have to do the error handling yourself. Also if the source is remote, you have to use the correct ssh command and escaping as well.

## Method 2: Use --pre-snapshot-cmd and --post-snapshot-cmd

The commands will be executed on the source side. Use the `--pre-snapshot-cmd` and `--post-snapshot-cmd` options for this.

For example:

```sh
zfs-autobackup \
 --pre-snapshot-cmd 'some-freeze-command'\
 --post-snapshot-cmd 'some-unfreeze-command'\
 --ssh-target backupserver backups/db1
```

Some rules:
* The pre and post commands are always executed on the source side. (via ssh if needed)
* If a pre-command fails, zfs-autobackup will exit with an error. (after executing the post-commands)
* All post-commands are always executed. Even if the pre-commands or actual snapshot have failed. This way you can be sure that stuff is always cleanedup and unfreezed.


