# Common problems you might encounter

## It keeps asking for my SSH password

You did not set up an SSH login with keys. See [Set up SSH login](Home#set-up-ssh-login).

## "cannot receive incremental stream: destination has been modified since most recent snapshot"

The target dataset has changes. zfs-autobackup usually finds this before the transfer, and then shows: "Target was changed after its latest snapshot."

Read [Mounting](Mounting) first.

* Always use `--clear-mountpoint`. See [Mounting](Mounting).
* Set `readonly=on` on the target dataset. This prevents changes to the contents of the dataset. zfs-autobackup can still receive new datasets and change properties.
* Use `--destroy-changes` one time to remove the changes.

If you see the ZFS error although you use `--destroy-changes`, the target was changed only seconds before the transfer. Run zfs-autobackup again.

## "Target has incompatible snapshots after the common snapshot"

The target has newer snapshots that are not on the source. Usually another tool or user made them. zfs-autobackup shows their names.

1. Make sure that you do not need these snapshots.
2. Use `--destroy-incompatible-snapshots` one time to destroy them.
3. Find the tool that makes them, and disable it for the target datasets.

## "No common snapshot" or "Target dataset exists, but has no snapshots"

An incremental transfer is not possible. zfs-autobackup can only overwrite the target dataset and send everything again.

**This destroys all snapshots and all data of that target dataset.** If you want to keep the old backup, use `zfs rename` to move the target dataset out of the target path. Its child datasets move too. zfs-autobackup then sends them all again. Do not keep the old backup in the target path, because `--destroy-missing` can destroy it there.

To overwrite the target dataset, use `--destroy-incompatible-datasets` one time. See [the manual](Manual#step-33-handle-incompatible-targets).

## "cannot receive incremental stream: invalid backup stream"

Usually this occurs when you make a snapshot on the target during a backup. Run zfs-autobackup again. It removes the partially received snapshot and starts again.

## "internal error: Invalid argument"

The target system does not fully support some properties. This can occur, for example, from Linux to FreeBSD.

Try `--filter-properties xattr` or `--ignore-transfer-errors`.

## zfs receive fails, but snapshot seems to be received successful.

This occurs between different operating systems, ZFS versions or feature sets.

Use `--ignore-transfer-errors`. zfs-autobackup then ignores the error, but still checks that it received the snapshot.

## "cannot receive incremental stream: kernel modules must be upgraded to receive this stream."

The target datasets are encrypted and you did not use `--encrypt`. See [Encryption](Encryption).

## "dataset is busy"

There can be different causes. First, look for holds on the snapshot:

```console
zfs holds zpool/fs1@snapshot1
```

Use `zfs release` to remove a hold. To not use holds, use `--no-holds`. Read [Common snapshots and holds](Common-snapshots-and-holds) before you do this.

## Other problems

* Questions about zfs-autobackup: [GitHub discussions](https://github.com/psy0rz/zfs_autobackup/discussions)
* Bugs and feature requests: [GitHub issues](https://github.com/psy0rz/zfs_autobackup/issues)
* General ZFS questions: [r/zfs](https://reddit.com/r/zfs)
