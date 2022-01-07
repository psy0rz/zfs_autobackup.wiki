## Performance tips

Depending on your situations, these performance tips may help a lot.

## Speeding up SSH

You can make your ssh connections persistent and greatly speed up zfs-autobackup:

On the server that initiates the backup add this to your ~/.ssh/config:

```console
Host *
    ControlPath ~/.ssh/control-master-%r@%h:%p
    ControlMaster auto
    ControlPersist 3600
```

Thanks @mariusvw :)

## Buffering and compression

Also it might help to use the `--buffer` option to use IO buffering during the data transfer. 

This might speed up things since it smooths out sudden IO bursts that are frequent during a zfs send or recv.

If you have a slow link and compressible data, look at the `--compress` option.

## Less zfs commands

You can make zfs-autobackup use less commands per snapshot transfer by:

* `--no-holds`: to prevent the hold/release commands.
* `--allow-empty`: to prevent commands to figure out if a snapshot would be empty.

## Disable progress (ZFS bug)

There is actually a performance regression in ZFS version 2: https://github.com/openzfs/zfs/issues/11560 

This will make it so that each transfer takes approx 1 second extra. This is a problem if you have lots of tiny transfers.

Use --no-progress as workaround.

## Some statistics

To get some idea of how fast zfs-autobackup is, I did some test on my laptop, with a SKHynix_HFS512GD9TNI-L2B0B disk. I'm using zfs 2.0.2.  

I created 100 empty datasets and measured the total runtime of zfs-autobackup. I used --no-holds, --allow-empty and ssh ControlMaster.

* without ssh: 15 seconds. (>6 datasets/s)
* either ssh-target or ssh-source=localhost: 20 seconds (5 datasets/s)
* both ssh-target and ssh-source=localhost: 24 seconds (4 datasets/s)

To be bold I created 2500 datasets, but that also was no problem. So it seems it should be possible to use zfs-autobackup with thousands of datasets.

If you need more performance let me know.


