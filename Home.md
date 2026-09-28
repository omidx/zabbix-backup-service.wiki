# Zabbix Backup Service

Operator documentation for version 2.1, covering a Zabbix MySQL/MariaDB database **and** Zabbix configuration/frontend files. The wrapper uses the same database engine as [MySQL Backup Service](https://github.com/omidx/mysql-backup-service), with Zabbix-specific configuration discovery, file archives and a combined scheduler.

## Read in order

1. [Installation](https://github.com/omidx/zabbix-backup-service/wiki/Installation) — prerequisites, permissions and validation.
2. [Configuration](https://github.com/omidx/zabbix-backup-service/wiki/Configuration) — Zabbix DB discovery, file paths and policies.
3. [Operations](https://github.com/omidx/zabbix-backup-service/wiki/Operations) — Full, Diff, files and bundle jobs; monitoring and pruning.
4. [Restore and recovery](https://github.com/omidx/zabbix-backup-service/wiki/Restore-and-recovery) — independent DB and file restores.
5. [Security and troubleshooting](https://github.com/omidx/zabbix-backup-service/wiki/Security-and-troubleshooting) — trust boundaries and failure checks.

| Artifact | Covers | Limit |
| --- | --- | --- |
| DB Full/Diff | Zabbix data including history/trends by default | Diff relies on retained source binlogs. |
| Zabbix files tar.gz with optional .age, .gpg or .enc suffix | Existing paths selected by `zabbix_files.paths` | Review paths to include site-specific scripts and frontend assets. |
| Manifest and SHA-256 | Completion and corruption checks | These are not signatures; verify and test both restore paths. |

`backup --type bundle` runs a database Full and then a files backup. The operations are sequential, not a single database/files transaction. Monitor each component separately.

Repository: [omidx/zabbix-backup-service](https://github.com/omidx/zabbix-backup-service) · [Security policy](https://github.com/omidx/zabbix-backup-service/blob/main/SECURITY.md).
