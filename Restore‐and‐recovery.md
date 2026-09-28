# Restore and recovery

Treat database and files recovery as two independent operations. Verify their timestamps and consistency before returning Zabbix to service.

## Database

1. Confirm the target: `[restore_target] enabled = true` with an isolated MySQL server. Disabled uses the **source** connection; a Full with `add_drop_database = true` can replace the database.
2. Inspect `list --component database` and `verify --component database`.
3. Restore the latest compatible Full/Diff chain:

```bash
sudo zabbix-backup-service restore --database zabbix --latest --yes
```

For explicit files use `--full PATH --diff PATH`. For exact PITR use `--latest --to-time "2026-09-20 14:37:12"`; it requires the **original source binary logs** from the Full coordinate onward. A stored Diff is a restore point, not an independent raw-binlog archive.

## Zabbix files

The archive stores paths relative to filesystem root. Restore to a **staging directory first**, inspect the tree and reconcile files deliberately:

```bash
sudo mkdir -p /tmp/zabbix-restore-test
sudo zabbix-backup-service restore-files --archive /backup/zabbix_backup/zabbix_files/full/FILE.tar.gz --target /tmp/zabbix-restore-test --yes
```

Only use `--target /` for a planned production restore after inspecting the archive and retaining an independent system snapshot. The implementation rejects path traversal, absolute symlinks, hard links and special entries; archives are not digitally signed, so accept them only from trusted storage. A temporary decrypted tar file is created during restore; protect temporary storage.

## Validate

Compare database and file backup times, start Zabbix services in your controlled order, inspect logs, verify frontend login and key monitoring functions. `restore-test` verifies the database in Docker but does not validate Zabbix itself.
