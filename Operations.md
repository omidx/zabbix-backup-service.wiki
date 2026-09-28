# Operations

## Commands

```bash
sudo zabbix-backup-service doctor
sudo zabbix-backup-service schedule
sudo zabbix-backup-service status
sudo zabbix-backup-service backup --type full
sudo zabbix-backup-service backup --type diff
sudo zabbix-backup-service backup --type files
sudo zabbix-backup-service backup --type bundle
sudo zabbix-backup-service list --component all
sudo zabbix-backup-service verify --component all
sudo zabbix-backup-service prune --component all --dry-run
sudo journalctl -u zabbix-backup-service -n 100 --no-pager
```

`bundle` runs a database Full followed by a Zabbix files archive; it does **not** make an atomic cross-component snapshot. `verify --quick` affects database verification; files still undergo their archive verification. Without `--dry-run`, `prune` removes old local bundles subject to database and file policies.

## Watch both components

Review DB backup state and the separately printed Zabbix files state. Check latest Full/Diff times, latest files archive, checksums, storage capacity, remote manifest publication, optional encryption keys and test-restoration results. The `restore-test` command checks database restoration in a disposable Docker container, not Zabbix file restoration or frontend usability.

## During upgrades

Review `zabbix_files.paths` after a Zabbix package/layout change. Keep old decryption keys for retained backups. Validate server/client version compatibility and binary logging before relying on Diff or PITR. Conduct a separate files restore drill to a staging path.
