## Monitoring if zfs-autobackup succeeds

zfs-autobackup gives an exit code:

| Exit code | Meaning |
|-----------|---------|
| `0`   | No important errors. |
| `x`   | The snapshots are correct, but `x` datasets failed with a fatal error. |
| `255` | Incorrect options or another large failure. Probably nothing succeeded. |

### Output

Without `--verbose` or `--debug`, zfs-autobackup only writes errors and warnings to stderr. No output means that all is correct. Thus, cron only sends you an email when there is a problem.

On a terminal (tty), zfs-autobackup also writes progress to stdout.

## Monitoring example with Zabbix-jobs

You can use my [zabbix-jobs](https://github.com/psy0rz/stuff/tree/master/zabbix-jobs) script. Put this command directly after zfs-autobackup in your cron job:

```console
zabbix-job-status backup_smartos01_fs1 daily $?
```

This sends the exit code to the Zabbix server. Zabbix also gives an alert if the job did not run for more than 2 days.
