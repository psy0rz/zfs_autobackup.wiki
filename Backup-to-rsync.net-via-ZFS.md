rsync.net has accounts with full ZFS support. You need a special ["zfs send capable" account](https://www.rsync.net/products/zfsintro.html). This is a VM with full root access.

This page shows how to back up to it.

## Basic backup

1. Set up the SSH key, so that your server can log in automatically:

   ```console
   [root@pve1 ~]# ssh-copy-id root@xxxxx.rsync.net
   ```

2. Log in and find the name of your pool. rsync.net made it for you:

   ```console
   [root@pve1 ~]# ssh root@xxxxx.rsync.net
   root@zh2040b:~ # zfs list
   NAME    USED  AVAIL     REFER  MOUNTPOINT
   data1   480K  1.04T       96K  /mnt/data1
   ```

   Your target is `data1`, or a dataset in it, for example `data1/pve1`.

3. Select the datasets to back up:

   ```console
   [root@pve1 ~]# zfs set autobackup:rsyncnet=true rpool/data/subvol-111-disk-0
   ```

4. Start the backup:

   ```console
   [root@pve1 ~]# zfs-autobackup -v --ssh-target root@xxxxx.rsync.net rsyncnet data1
     ...
     #### Synchronising
     [Target] data1/rpool/data: Creating filesystem and parents
     [Target] data1/rpool/data/subvol-111-disk-0@rsyncnet-20220114000822: receiving full
   >>> Transfer 6% 16MB/s (total 2022MB, 1 minutes left)
   ```

## Security considerations

The backup VM is a dedicated VM. You are the only user. These considerations are the same for all cloud providers, not only rsync.net.

### Cloud provider

rsync.net is a professional and trustworthy company. But know these risks:

* rsync.net staff can log in to your VM for support. If the encryption key is loaded on the target, they can read your data.
* You can remove their SSH key to prevent access.
* For the best protection, encrypt the data on the source. zfs-autobackup then sends it encrypted. See [Encryption](Encryption).

### Ransomware

| Method | Risk |
|--------|------|
| Push (the source logs in to rsync.net) | Ransomware on your server can also get access to your backups. |
| Pull (rsync.net logs in to the source) | Ransomware on your server cannot get access to your backups. But a person with access to your rsync.net VM can get access to your server. |

## Upgrading

For a FreeBSD upgrade, rsync.net staff contact you. They can install a new image on your VM. Your data stays, because it is on a separate disk. They also move important files, for example `.ssh/authorized_keys`.

## Conclusion

After 2 years of tests, I can say that rsync.net is a very good solution for offsite ZFS backups.

Note: After I made this page, rsync.net let me keep the account as sponsorship. Thanks :)
