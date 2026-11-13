## Thinning out obsolete snapshots

The thinner destroys old snapshots on the source and on the target. A **schedule** tells it which snapshots to keep.

## The schedule

Set the schedule with `--keep-source=...` and `--keep-target=...`. The default is `10,1d1w,1w1m,1m1y`.

A schedule is a list of rules, separated by `,`. There are two types of rules:

* **A number**, for example `10`: Always keep this number of most recent snapshots.
* **An interval and a TTL**, for example `1d1w`:

![Thinner rule format: interval and TTL](thinner-rule.svg)

* **Interval**: The rule divides the time into blocks of this size. It keeps one snapshot per block.
* **TTL** (time to live): The rule does not keep snapshots that are older than this.

Thus `1d1w` means: "Keep one snapshot per day, for one week."

Time units: `y` (years), `m` (months), `d` (days), `h` (hours), `min` (minutes), `s` (seconds).

## How the thinner selects snapshots

1. Each rule divides the time into blocks of its interval.
2. In each block, the rule keeps the **oldest** snapshot. It ignores blocks that are older than its TTL.
3. A snapshot stays when **at least one** rule keeps it. The thinner destroys all other snapshots.

Example: the schedule `1d1w,1w1m`, with a snapshot every 12 hours for 3 weeks (42 snapshots):

![Thinner example: schedule 1d1w,1w1m](thinner-example.svg)

* `1d1w` keeps the oldest snapshot of each of the last 7 days.
* `1w1m` keeps the oldest snapshot of each of the 3 weeks.
* Both rules keep the same snapshot one time. The result is 9 kept and 33 destroyed.

The blocks have fixed positions in time. They do not move when you make more or fewer snapshots.

The thinner is stateless: it does this calculation again each run, with the timestamps of the existing snapshots. Thus:

* You can change the schedule at any time.
* If backups fail for some time, the thinner keeps the snapshots that are nearest to the schedule.

## Tips

* The sequence of the rules has no effect.
* Use `0` to keep as few snapshots as possible. Use a large number to keep all snapshots.
* Run zfs-autobackup at least as often as your smallest interval. For example: for hourly snapshots, run it each hour.
* Use `--verbose` to see what your schedule does:

```console
[root@backup ~]# zfs-autobackup -v offsite1 --keep-source=10,1d1w,1w1m,1m1y
  ...
  [Source] Keep the last 10 snapshots.
  [Source] Keep every 1 day, delete after 1 week.
  [Source] Keep every 1 week, delete after 1 month.
  [Source] Keep every 1 month, delete after 1 year.
...
```

## Which snapshots does the thinner examine?

The thinner only examines snapshots with a name that agrees with `--snapshot-format`:

* On the source: only snapshots of **selected** datasets.
* On the target: **all** snapshots, recursively.

On the source, the thinner does not destroy snapshots that the target schedule still needs and that zfs-autobackup did not send yet.

Since v4.0, the thinner can also destroy the common snapshot on the source. zfs-autobackup keeps a [bookmark](Common-snapshots-and-holds) of it, so incremental sends stay possible.

## Destroying missing datasets

A missing dataset exists on the target, but not on the source, because you destroyed or deselected it.

The thinner continues to thin out a missing dataset with the schedule (unless you use `--no-thinning`). It never destroys the last snapshot.

To destroy missing datasets, set a deadline with `--destroy-missing`. For example, `--destroy-missing 30d` starts 30 days after the last snapshot. After the deadline, zfs-autobackup:

1. Destroys all its snapshots of the dataset, except the last snapshot. The schedule has no effect on this.
2. Destroys the dataset, but only if:
   * The dataset has no direct child filesystems or volumes.
   * The only snapshot that remains is the last snapshot that zfs-autobackup made.
   * That snapshot has no clones.
