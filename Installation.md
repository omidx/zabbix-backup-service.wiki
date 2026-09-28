# Installation

## Prerequisites

- Linux, Python 3.8+, systemd, a Zabbix server with MySQL/MariaDB database.
- Native `mysql`, `mysqldump`, `mysqlbinlog` tools when automatic `zabbix_server.conf` discovery is enabled.
- Read access to the selected Zabbix files and enough local disk for temporary plaintext archives.
- Optional rclone, age/GPG/OpenSSL, Docker and AWS CLI for their respective features.

Automatic DB discovery is native-only. For a Docker database, set `[zabbix] database_from_server_config = false` and configure `[mysql]` manually, including tools-container access for `mysqlbinlog`.

## Install and validate

```bash
git clone https://github.com/omidx/zabbix-backup-service.git
cd zabbix-backup-service
sudo ./install.sh
sudoedit /etc/zabbix-backup-service/zabbix-backup.conf
sudo chmod 600 /etc/zabbix-backup-service/zabbix-backup.conf
sudo zabbix-backup-service config-test
sudo zabbix-backup-service doctor
sudo zabbix-backup-service schedule
sudo zabbix-backup-service backup --type bundle
sudo zabbix-backup-service verify --component all
sudo systemctl start zabbix-backup-service
```

The installer enables the unit but does not immediately start it. It preserves existing config and credential files. Check permissions on `/etc/zabbix/zabbix_server.conf`, the configured backup root and any additional paths.

For initial acceptance, restore both database and files to **isolated** targets, then validate frontend and server configuration. See [Restore and recovery](https://github.com/omidx/zabbix-backup-service/wiki/Restore-and-recovery).
