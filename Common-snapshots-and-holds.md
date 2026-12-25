## Common snapshots, holds and bookmarks

![image](https://user-images.githubusercontent.com/1179017/165788773-b6e1301d-bc55-4b17-9ef0-a327e791b765.png)

If you are new to ZFS, these terms can be confusing. This page explains them.

**Summary:** Do not use `--no-holds`. Do not delete bookmarks (the names with a `#`).

## Common snapshots

ZFS can do incremental transfers: it sends only the differences between two snapshots. For this, ZFS has these rules:

* The start snapshot must exist on the source and on the target. This is the **common snapshot**. Since v4.0, a bookmark on the source is also sufficient. See below.
* The target must not have changes after the common snapshot. Usually this does not occur. If it occurs, use `--destroy-changes`, or `--destroy-incompatible-snapshots` if the changes are in newer snapshots.
* The encryption must be compatible. See [Encryption](Encryption).

**Without a common snapshot or bookmark, ZFS must send the full dataset again.** Since v4.0, zfs-autobackup sees all target snapshots as incompatible in this situation. Use `--destroy-incompatible-datasets` to overwrite the target dataset and start again. **This destroys all snapshots and data of that target dataset.**

zfs-autobackup tells you when you need one of these options. See [the manual](Manual#step-33-handle-incompatible-targets) for the differences.

## Bookmarks (new in v4.0)

After each successful transfer, zfs-autobackup makes a ZFS **bookmark** of the common snapshot on the source.

A bookmark uses almost no space. It can be the start point of an incremental `zfs send`, also after ZFS destroyed the snapshot. Thus, the thinner can destroy the common snapshot on the source, and incremental backups stay possible. This is useful with a short `--keep-source` schedule and for offline backups.

The bookmark name contains the GUID of the target dataset. For example:

`pool/fs#offsite1-20260612120000__12345678901234567`

Thus, you can send the same backup to more than one target. Each target has its own bookmark on the source.

Notes:

* Bookmarks need the `bookmark_written` pool feature on the two pools. If the feature is not available, zfs-autobackup shows a warning and only uses holds.
* Use `--no-bookmarks` to disable bookmarks.
* zfs-autobackup uses bookmarks and holds together.

## Holds to the rescue

A **hold** prevents the destruction of a snapshot. You cannot destroy a snapshot with a hold until you release it with `zfs release`. Use `zfs holds` to see the holds of a snapshot.

zfs-autobackup puts a hold on the common snapshot, on the source and on the target. It releases the hold when there is a newer common snapshot.

Because of holds, `zfs destroy` can give `Dataset is busy`. Do not use `--no-holds` to prevent this. Read the next section first.

## Holds and offline backups

Holds are very important for offline backups.

Usually, you [split the snapshot job and the backup job](Home#splitting-up-snapshot-and-backup-jobs). The snapshot job then still connects to the target. It finds the common snapshot and does not destroy it. It also destroys old source snapshots that the target does not need.

An offline backup (for example a USB disk) is not always available. Thus, you must run zfs-autobackup without a target. It then only makes snapshots and thins them with `--keep-source`.

In this mode, zfs-autobackup uses the holds to find the common snapshots. Without holds, it can destroy them, especially with a short `--keep-source` schedule.

Since v4.0, this is less risky: if the common snapshot on the source is destroyed, the bookmark remains. The next backup can still be incremental.
