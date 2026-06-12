## Common snapshots, holds and bookmarks

![image](https://user-images.githubusercontent.com/1179017/165788773-b6e1301d-bc55-4b17-9ef0-a327e791b765.png)

If you're new to ZFS these terms can be quite confusing. Whats going on?

**TLDR:** never use --no-holds. never delete bookmarks (the thing with a # in it)

## Common snapshots

ZFS can do incremental transfers via snapshots. It does this very efficiently by sending over the differences between two snapshots. 

There are a few rules for ZFS however:

* The same starting snapshot has to exist on both target and source. So its a common snapshot. (Since v4.0 a bookmark on the source also works, see below)
* There cant be any newer snapshots on the target. (Normally should not happen, otherwise use --destroy-incompatible)
* Encryption has to be compatible (See [[Encryption]])

**If there is no snapshot or bookmark in common, the whole dataset has to be resent.** Since v4.0 this situation is handled as all target snapshots being incompatible: it can be resolved by running zfs-autobackup with `--destroy-incompatible -F`. (zfs-autobackup will tell you when to do this, since these options can be dangerous.) In older versions you had to destroy the snapshots of the target dataset manually and run zfs-autobackup -F.

## Bookmarks (new in v4.0)

Since v4.0, zfs-autobackup creates a ZFS bookmark of the common snapshot on the source side after every successful transfer.

A bookmark is a very cheap pointer that can serve as the starting point for an incremental `zfs send`, even after the snapshot it was created from has been destroyed. This means the thinner is now free to destroy the common snapshot on the source: incremental backups will still be possible via the bookmark. This is especially useful with tight `--keep-source` schedules and for offline backups.

The bookmark name is tagged with the GUID of the target dataset, for example: `pool/fs#offsite1-20260612120000__12345678901234567`

Because of this tag, you can send the same backup to multiple targets: each target gets its own bookmark on the source and they won't interfere with each other.

Notes:

* Bookmarks require the `bookmark_written` pool feature on both pools. If it's not available, zfs-autobackup warns and falls back to only using holds.
* Use `--no-bookmarks` to disable the use of bookmarks.
* Holds are still used as well: bookmarks and holds complement each other.



## Holds to the rescue

To prevent accidental deletion of the common snapshot we use "holds". A snapshot that is held cannot be destroyed, until its released with `zfs release`. (Use `zfs holds` to see the holds for a specific snapshot)

zfs-autobackup will automatically hold the common snapshot on both sides. It will automatically release them as soon as there is a newer common snapshot. 

This can be quite frustrating for new users who try to delete old datasets that still have holds. (`Dataset is busy`) So you might be tempted to use `--no-holds`. Usually this is fine, but keep on reading.

## Holds and offline backups

For offline backups holds are even more important.

Normally when you split up the snapshotting part and backupping part you would do it like this: [[https://github.com/psy0rz/zfs_autobackup/wiki#splitting-up-snapshot-and-backup-job]]

The snapshotter will still connect to the target server and figure out the common snapshot so that they wont be destroyed. It can also cleanup old snapshots from the source if it sees that target doesn't need them (anymore)

However, if you have an offline backup (e.g. a USB disk that you sometimes connect), you are forced to use the snapshot-only tool. You would just run zfs-autobackup without specifying a target dataset or ssh-target. In that case it only makes snapshots and cleans up old snapshots according to the --keep-source schedule.

Now holds are very important: In snapshot-only mode it looks at the holds to see which snapshots are common. Otherwise it might accidentally destroy them if you have a tight --keep-source schedule.

Since v4.0 this situation is less fragile: even if the common snapshot does get destroyed on the source, the bookmark that zfs-autobackup created for it survives, and the next backup can still be incremental.
