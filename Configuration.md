# Configuration

Start from [zabbix-backup.conf.example](https://github.com/omidx/zabbix-backup-service/blob/main/zabbix-backup.conf.example); installed path: `/etc/zabbix-backup-service/zabbix-backup.conf`.

## Native database discovery

```ini
[zabbix]
server_config = /etc/zabbix/zabbix_server.conf
database_from_server_config = true
runtime_dir = /run/zabbix-backup-service
```

The wrapper reads `DBName`, `DBUser`, `DBPassword`, host/port/socket and supported `DBTLS*` settings, including recursive `Include=` files. It creates a private `0600` MySQL option file under `/run` and deletes it on normal exit. If a deployment uses Docker, set discovery to `false`, configure source credentials securely in `[mysql]` and confirm the tools can reach the DB.

## Files and backup scope

```ini
[zabbix_files]
enabled = true
schedule = 15 2 * * *
paths = /etc/zabbix,/usr/share/zabbix,/usr/share/zabbix-*,/usr/lib/zabbix
exclude_patterns = *.sock,*.pid
allow_empty_paths = false
```

Only paths that exist are archived. Add deployment-specific external scripts, modules and frontend paths as needed. Inspect the resulting archive for secrets and omissions. Zabbix history and trend **database tables are included** by default; if you exclude tables, disable that DB's Diff schedule.

## Schedule, retention and recovery

Default database schedules: Full at 02:00, Diff hourly; files at 02:15. Database and files have separate GFS settings and minimum backup counts. Set `[restore_target] enabled = true` with an isolated destination before doing database restoration; disabled means restore falls back to the source.

Age/GPG/OpenSSL and remote rclone settings apply to both database and files payloads. Final encryption still leaves a plaintext local staging archive. The local/remote deletion policies differ: remote deletion with local prune requires `remote.prune_with_local = true`. Test Object Lock on the remote provider.

Run `config-test`, `doctor` and `schedule` after any changes.
