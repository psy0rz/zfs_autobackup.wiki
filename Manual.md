## Reference manual

New to zfs-autobackup? Read [Getting started](Home) first. It shows how to do the usual tasks. This manual explains how zfs-autobackup works and what each option does.

## What's new in v4.1

* **Clear `--destroy-...` options**: `--rollback`, `--force`, `-F` and `--destroy-incompatible` are removed and give an error. Three new options replace them. The name of each option tells you what you can lose. See [Incompatible targets](#step-33-handle-incompatible-targets).

  | Old option | New option |
  |------------|------------|
  | `--rollback` | `--destroy-changes` |
  | `--destroy-incompatible` | `--destroy-incompatible-snapshots` |
  | `--force` or `-F`, to remove changes on the target | `--destroy-changes` |
  | `--force` or `-F`, to overwrite an existing target dataset | `--destroy-incompatible-datasets` |
  | `--destroy-incompatible -F` | `--destroy-incompatible-datasets` |

* **Safer than `-F`**: `-F` could also destroy newer target snapshots without a message. zfs-autobackup now shows each snapshot that it destroys.
* **`--test` finds changes on the target**: a target that was changed after its latest snapshot now also gives an error with `--test`.
* **`--no-send` ignores incompatible targets**: if there is nothing to send, an incompatible target does not give an error, and the `--destroy-changes` and `--destroy-incompatible-...` options destroy nothing.

## What's new in v4.0

* **Bookmarks**: After each successful transfer, zfs-autobackup bookmarks the common snapshot on the source. The thinner can then destroy the snapshot, and incremental sends stay possible. The bookmark has the GUID of the target dataset, so you can send the same backup to more than one target. Disable with `--no-bookmarks`. See [Common snapshots and holds](Common-snapshots-and-holds).
* **Clones**: zfs-autobackup keeps clone relationships. It does not replicate clones as full datasets anymore. It includes the clone-origin snapshots automatically. Disable with `--no-clone`.
* **`autobackup:` properties are filtered**: zfs-autobackup filters all properties that start with `autobackup:` when it receives a dataset. This prevents recursive replication between backup partners. `--exclude-received` is removed and gives an error. To remove existing properties on the target, do this one time: `zfs inherit -r autobackup:backup1 pool/backup1`
* **Missing common snapshot**: zfs-autobackup now sees all target snapshots as incompatible. Use `--destroy-incompatible-datasets` to overwrite the target dataset and start again. You do not have to destroy the target dataset manually. zfs-autobackup tells you when to use this option.
* **Migration from other tools**: zfs-autobackup can start from any common snapshot or bookmark, also when the name does not agree with `--snapshot-format`.
* **Tags**: `--tag` adds an administrative tag to snapshot names.
* Python 3.2 or higher is necessary. Python 2 is not supported anymore.

### Usage

```
usage: zfs-autobackup [--help] [--test] [--verbose] [--debug] [--debug-output] [--progress] [--utc] [--version]
                      [--ssh-config CONFIG-FILE] [--ssh-source USER@HOST] [--ssh-target USER@HOST]
                      [--property-format FORMAT] [--snapshot-format FORMAT] [--hold-format FORMAT] [--strip-path N]
                      [--tag-seperator STRING] [--tag TAG] [--exclude-unchanged BYTES]
                      [--exclude-snapshot-pattern EXCLUDE_SNAPSHOT_PATTERN] [--no-snapshot]
                      [--pre-snapshot-cmd COMMAND] [--post-snapshot-cmd COMMAND] [--min-change BYTES] [--allow-empty]
                      [--other-snapshots] [--set-snapshot-properties PROPERTY=VALUE,...] [--no-guid-check] [--no-send]
                      [--no-holds] [--no-bookmarks] [--no-clone] [--clear-refreservation] [--clear-mountpoint]
                      [--filter-properties PROPERTY,...] [--set-properties PROPERTY=VALUE,...] [--destroy-changes]
                      [--destroy-incompatible-snapshots] [--destroy-incompatible-datasets] [--ignore-transfer-errors]
                      [--decrypt] [--encrypt] [--zfs-compressed] [--compress [TYPE]] [--rate DATARATE] [--buffer SIZE]
                      [--buffer-chunk-size BUFFERCHUNKSIZE] [--send-pipe COMMAND] [--recv-pipe COMMAND]
                      [--no-thinning] [--no-thinning-missing] [--keep-source SCHEDULE] [--keep-target SCHEDULE]
                      [--destroy-missing SCHEDULE]
                      [BACKUP-NAME] [TARGET-PATH]

zfs-autobackup v4.1-beta1 - (c)2026 E.H.Eefting (edwin@datux.nl)

positional arguments:
  BACKUP-NAME           Name of the backup to select
  TARGET-PATH           Target ZFS filesystem (optional)

Common options:
  --help, -h            show help
  --test, --dry-run, -n
                        Dry run, dont change anything, just show what would be done (still does all read-only
                        operations)
  --verbose, -v         verbose output
  --debug, -d           Show zfs commands that are executed, stops after an exception.
  --debug-output        Show zfs commands and their output/exit codes. (noisy)
  --progress            show zfs progress output. Enabled automaticly on ttys. (use --no-progress to disable)
  --utc                 Use UTC instead of local time when dealing with timestamps for both formatting and parsing. To
                        snapshot in an ISO 8601 compliant time format you may for example specify --snapshot-format
                        "{}-%Y-%m-%dT%H:%M:%SZ". Changing this parameter after-the-fact (existing snapshots) will
                        cause their timestamps to be interpreted as a different time than before.
  --version             Show version.

SSH options:
  --ssh-config CONFIG-FILE
                        Custom ssh client config
  --ssh-source USER@HOST
                        Source host to pull backup from.
  --ssh-target USER@HOST
                        Target host to push backup to.

String formatting options:
  --property-format FORMAT
                        Name of the ZFS user-property used to select datasets for this backup. The literal "{}" is
                        substituted with BACKUP-NAME. Default: autobackup:{}
  --snapshot-format FORMAT
                        Format of the snapshot-name part after the "@". The literal "{}" is substituted with BACKUP-
                        NAME, then strftime-codes (e.g. %Y %m %d %H %M %S) are expanded against the current time. Must
                        not contain the tag-seperator. Default: {}-%Y%m%d%H%M%S
  --hold-format FORMAT  Name of the zfs-hold placed on snapshots to prevent accidental deletion. The literal "{}" is
                        substituted with BACKUP-NAME. Default: zfs_autobackup:{}
  --strip-path N        Number of directories to strip from target path.
  --tag-seperator STRING
                        Tag seperator for snapshots and bookmarks. Default: __
  --tag TAG             Backup tag to add to snapshots names. (For administrative purposes)

Selection options:
  --exclude-unchanged BYTES
                        Exclude datasets that have less than BYTES data changed since any last snapshot. (Use with
                        proxmox HA replication)
  --exclude-snapshot-pattern EXCLUDE_SNAPSHOT_PATTERN
                        Regular expression to match snapshots that will be ignored.

Snapshot options:
  --no-snapshot         Don't create new snapshots (useful for finishing uncompleted backups, or cleanups)
  --pre-snapshot-cmd COMMAND
                        Run COMMAND before snapshotting (can be used multiple times.
  --post-snapshot-cmd COMMAND
                        Run COMMAND after snapshotting (can be used multiple times.
  --min-change BYTES    Only create snapshot if enough bytes are changed. (default 1)
  --allow-empty         If nothing has changed, still create empty snapshots. (Same as --min-change=0)
  --other-snapshots     Send over other snapshots as well, not just the ones created by this tool.
  --set-snapshot-properties PROPERTY=VALUE,...
                        List of properties to set on the snapshot.
  --no-guid-check       Dont check guid of common snapshots. (faster)

Transfer options:
  --no-send             Don't transfer snapshots (useful for cleanups, or if you want a separate send-cronjob)
  --no-holds            Don't hold snapshots. (Faster. Allows you to destroy common snapshot.)
  --no-bookmarks        Don't use bookmarks.
  --no-clone            Don't preserve clone relationships during replication. Source datasets that are clones will be
                        replicated as full standalone datasets.
  --clear-refreservation
                        Filter "refreservation" property. (recommended, saves space. same as --filter-properties
                        refreservation)
  --clear-mountpoint    Set property canmount=noauto for new datasets. (recommended, prevents mount conflicts. same as
                        --set-properties canmount=noauto)
  --filter-properties PROPERTY,...
                        List of properties to "filter" when receiving filesystems. (you can still restore them with
                        zfs inherit -S)
  --set-properties PROPERTY=VALUE,...
                        List of propererties to override when receiving filesystems. (you can still restore them with
                        zfs inherit -S)
  --destroy-changes     Discard changes made on the target after its latest snapshot. (normally you can prevent
                        changes by setting the readonly property on the target_path to on)
  --destroy-incompatible-snapshots
                        Destroy incompatible target snapshots that are newer than the common snapshot, also if they
                        were not made by this tool. Use with care! (implies --destroy-changes)
  --destroy-incompatible-datasets
                        DANGER: Overwrite existing target datasets that have no common snapshot, destroying ALL their
                        snapshots and data. (implies --destroy-incompatible-snapshots. Useful to start over, or for
                        the first run with --strip-path=1)
  --ignore-transfer-errors
                        Ignore transfer errors (still checks if received filesystem exists. useful for acltype errors)
  --decrypt             Decrypt data before sending it over.
  --encrypt             Encrypt data after receiving it.
  --zfs-compressed      Transfer blocks that already have zfs-compression as-is.

Data transfer options:
  --compress [TYPE]     Use compression during transfer, defaults to zstd-fast if TYPE is not specified. (gzip, pigz-
                        fast, pigz-slow, zstd-fast, zstd-slow, zstd-adapt, xz, lzo, lz4)
  --rate DATARATE       Limit data transfer rate in Bytes/sec (e.g. 128K. requires mbuffer.)
  --buffer SIZE         Add zfs send and recv buffers to smooth out IO bursts. (e.g. 128M. requires mbuffer)
  --buffer-chunk-size BUFFERCHUNKSIZE
                        Tune chunk size when mbuffer is used. (requires mbuffer.)
  --send-pipe COMMAND   pipe zfs send output through COMMAND (can be used multiple times)
  --recv-pipe COMMAND   pipe zfs recv input through COMMAND (can be used multiple times)

Thinner options:
  --no-thinning         Do not destroy any snapshots.
  --no-thinning-missing
                        Do not thin the snapshots of target datasets that are missing on the source, keeping their
                        whole history. They are only reported. Implied by --no-thinning.
  --keep-source SCHEDULE
                        Thinning schedule for old source snapshots. Default: 10,1d1w,1w1m,1m1y
  --keep-target SCHEDULE
                        Thinning schedule for old target snapshots. Default: 10,1d1w,1w1m,1m1y
  --destroy-missing SCHEDULE
                        Destroy datasets on target that are missing on the source. Specify the time since the last
                        snapshot, e.g: --destroy-missing 30d

```

## Safe defaults

By default, zfs-autobackup:

* Keeps all dataset properties. This can cause problems, for example with [Mounting](Mounting).
* Keeps the full dataset paths. To change this, see [Stripping the path](Home#stripping-the-path).
* Only changes snapshots that agree with the zfs-autobackup format.
* Does not destroy changes, incompatible snapshots or existing datasets on the target. It stops and tells you which `--destroy-...` option you need.
* Checks everything, and stops early with a clear message.

Most options change one of these defaults.

### Good for scripting: No config files

zfs-autobackup has no config files. This makes it easy to use in scripts for complex setups. For an example, see [Example Proxmox](Example-Proxmox).

## Common options

### Testing and debugging

| Option | Use |
|--------|-----|
| `--verbose`, `-v` | Shows what zfs-autobackup does. Always recommended. |
| `--test` | Does all read-only operations, but changes nothing. Use it for a new setup. |
| `--debug` | Shows all ZFS commands. Stops at the first failed dataset and shows a stack trace. Do not use it in production. |
| `--debug-output` | Also shows the output of each command. |

### SSH source and target options

* `--ssh-source USER@HOST`: Pull the backup from this host.
* `--ssh-target USER@HOST`: Push the backup to this host.

Without these options, zfs-autobackup works locally.

Put other SSH settings, for example a port, in `~/.ssh/config`, or in the file that you give with `--ssh-config CONFIG-FILE`.

# Backup procedure

zfs-autobackup does these steps in this sequence.

## Step 1: Selecting

zfs-autobackup selects the datasets with a ZFS property. The name of the property is `autobackup:BACKUP-NAME`. Change it with `--property-format`.

| Value    | Selects                                      |
|----------|----------------------------------------------|
| `true`   | The dataset and all its children.            |
| `false`  | Nothing. This excludes the dataset and all its children. |
| `child`  | Only the children, not the dataset.          |
| `parent` | Only the dataset, not the children. (v3.2 or higher) |

If no dataset has this property, zfs-autobackup stops with an error.

These options exclude more datasets or snapshots:

* `--exclude-unchanged BYTES`: Exclude datasets with less than BYTES of changes since the last snapshot. Use this with Proxmox HA replication.
* `--exclude-snapshot-pattern REGEX`: Ignore snapshots that agree with this regular expression.

`--exclude-received` is removed in v4.0. zfs-autobackup now filters all `autobackup:` properties on received datasets. To remove existing properties on a target, do this one time: `zfs inherit -r autobackup:BACKUP-NAME pool/BACKUP-NAME`

## Step 2: Snapshotting

zfs-autobackup makes a snapshot of each selected dataset. It uses one `zfs snapshot` command per pool, so the snapshots of a pool are atomic.

Use `--no-snapshot` to skip this step. zfs-autobackup then only syncs existing snapshots.

### Snapshot format

The snapshot name contains a timestamp. The [Thinner](Thinner) uses it to find obsolete snapshots.

* `--snapshot-format`: Changes the name format. It uses [Python strftime codes](https://www.w3schools.com/python/python_datetime.asp). zfs-autobackup usually ignores snapshots with a different format.
* `--utc`: Use UTC for timestamps.

### Tags (new in v4.0)

`--tag` adds an administrative tag to the snapshot name. `--tag-seperator` (default `__`) separates the tag from the name. For example, `--tag mytag` gives:

`pool/fs@offsite1-20260612120000__mytag`

Snapshots with different tags are still part of the same backup. zfs-autobackup also uses tags for bookmarks: it tags them with the GUID of the target dataset. See [Common snapshots and holds](Common-snapshots-and-holds).

`--snapshot-format` and `--tag` must not contain the tag separator.

### Pre- and post snapshot commands

Use `--pre-snapshot-cmd` and `--post-snapshot-cmd` to run commands before and after the snapshot. See [PrePost](PrePost).

### Skipping conditions

zfs-autobackup does not make a snapshot of a dataset without changes since the last snapshot. These options change this:

* `--min-change BYTES`: Only make a snapshot if at least BYTES changed. Default: 1.
* `--allow-empty`: Also make empty snapshots. This is the same as `--min-change=0`.

### Other options

* `--set-snapshot-properties PROPERTY=VALUE,...`: Set these properties on the new snapshot.

## Step 3: Synchronising

zfs-autobackup only does this step if you give a `TARGET-PATH`. Without it, zfs-autobackup is a snapshot tool and stops after step 2.

For each selected source dataset, zfs-autobackup does these steps:

### Step 3.1: Planning

If the target dataset exists, zfs-autobackup:

1. Finds the [common snapshot or bookmark](Common-snapshots-and-holds). Since v4.0, a bookmark on the source can also be the start point. Its name does not have to agree with `--snapshot-format`. This makes migration from other tools easy.
2. Checks the GUID of the common snapshot. `--no-guid-check` disables this.
3. Finds the incompatible snapshots: target snapshots that are newer than the common snapshot. Newer snapshots without changes are compatible, unless the transfer uses [raw mode](Encryption). If there is no common snapshot or bookmark, all target snapshots are incompatible. See [step 3.3](#step-33-handle-incompatible-targets).

Then the [Thinner](Thinner) finds the obsolete snapshots. It only examines snapshots that agree with `--snapshot-format`. With `--no-thinning`, there are no obsolete snapshots.

### Step 3.2: Pre-clean

zfs-autobackup destroys the obsolete snapshots on the source and on the target. This makes space for the sync. `--no-thinning` disables this.

### Step 3.3: Handle incompatible targets

Sometimes the target has something that prevents the transfer. zfs-autobackup never destroys this without your permission. The dataset fails before the transfer, and the error tells you which option you need.

There are three levels. Each level includes the levels above it:

| Option | Use it when | What you lose on the target |
|--------|-------------|-----------------------------|
| `--destroy-changes` | The target was changed after its latest snapshot. | The changes after the latest snapshot. All snapshots stay. |
| `--destroy-incompatible-snapshots` | The target has incompatible snapshots after the common snapshot. | The incompatible snapshots and all changes after the common snapshot. This includes snapshots that other tools or users made. |
| `--destroy-incompatible-datasets` | The target dataset exists, but there is no common snapshot. | **All snapshots and all data of the target dataset.** zfs-autobackup sends the full dataset again. |

The options do nothing if they are not necessary. For example, `--destroy-incompatible-datasets` does not overwrite a target dataset that has a common snapshot.

Obey these rules:

1. Read the error first, and find the cause.
2. Use the option from the error message. Do not use a higher level.
3. Add `--test` to see what zfs-autobackup will destroy.
4. Use the option one time. Do not put it in your script.

If there is nothing to send, or with `--no-send`, zfs-autobackup skips this step.

To prevent changes on the target, see [Mounting](Mounting) and set `readonly=on` on the target dataset.

These options have no relation to `--destroy-missing`. See [step 4](#step-4-handle-missing-datasets).

### Step 3.4: Transferring snapshots

zfs-autobackup transfers the snapshots. `--no-send` disables this.

For each snapshot, zfs-autobackup:

* Resumes an aborted transfer, if necessary.
* Applies the [Encryption](Encryption) options `--encrypt` and `--decrypt`.
* Transfers the data with the [transfer options](Piping): `--zfs-compressed`, `--compress`, `--send-pipe`, `--recv-pipe`, `--buffer` and `--rate`.
* Filters and sets properties with `--filter-properties` and `--set-properties`. Since v4.0, it always filters `autobackup:` properties.
* Adds and releases [holds](Common-snapshots-and-holds). `--no-holds` disables this. `--hold-format` sets the name of the hold.
* Bookmarks the new common snapshot on the source (new in v4.0). `--no-bookmarks` disables this.

After the first snapshot of a new target dataset, zfs-autobackup tries to [mount](Mounting) the target.

zfs-autobackup destroys the obsolete snapshots from the planning step as soon as possible.

With `--other-snapshots`, zfs-autobackup also transfers snapshots that do not agree with `--snapshot-format`. It never destroys these snapshots.

#### Extra transfer options

* `--ignore-transfer-errors`: Ignore ZFS transfer errors. zfs-autobackup still checks that the received dataset exists. This is useful for some `acltype` errors.
* `--clear-refreservation`: Filter the `refreservation` property. This saves space. Recommended.
* `--clear-mountpoint`: Set `canmount=noauto` on new datasets. This prevents mount conflicts. Recommended. See [Mounting](Mounting).
* `--strip-path N`: Remove N parts from the target path. See [Stripping the path](Home#stripping-the-path).

#### Clones (new in v4.0)

If a selected source dataset is a clone, zfs-autobackup also makes the target dataset a clone. This saves space and transfer time, for example with Proxmox linked clones.

zfs-autobackup includes the snapshots that are clone origins, also when they are not selected.

Use `--no-clone` to replicate clones as full datasets.

## Step 4: Handle missing datasets

A missing dataset is a dataset in the target path that is not selected on the source anymore. See [Destroying missing datasets](Thinner#destroying-missing-datasets) (`--destroy-missing`).

## Thinner

The thinner finds and destroys obsolete snapshots. See [Thinner](Thinner) (`--keep-source` and `--keep-target`).

## Running without root

To run zfs-autobackup without root, give these ZFS permissions.

On the source:

```console
root@source:~# zfs allow -u localuser mount,send,hold,snapshot,destroy,release,bookmark rpool
```

Since v4.0, the `bookmark` permission is necessary, unless you use `--no-bookmarks`.

On the target:

```console
root@target:~# zfs allow -u remoteuser compression,mountpoint,create,mount,receive,rollback,destroy,release,hold,userprop,readonly,canmount,dedup tank/backups/rpool
```

You can try to remove permissions that your setup does not need.

### /dev/zfs permissions

On some distributions, for example Alpine Linux, normal users cannot write to `/dev/zfs`. To repair this:

```console
chmod 666 /dev/zfs
```

This is safe. The ZFS kernel module controls the access itself, with `zfs allow`.
