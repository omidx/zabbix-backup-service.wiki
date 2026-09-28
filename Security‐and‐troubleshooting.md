# Security and troubleshooting

Use the repository [SECURITY.md](https://github.com/omidx/zabbix-backup-service/blob/main/SECURITY.md) for private vulnerability reporting. A Zabbix files backup often includes DB passwords, TLS private keys and frontend secrets.

## Hardening

- Limit access to `/etc/zabbix/zabbix_server.conf`, its included files, the service config, `/run/zabbix-backup-service`, backup/log directories, rclone credentials and encryption identities.
- The provided systemd service runs as root. Treat its file path list and any Docker socket access as privileged; review `zabbix_files.paths` for unexpected directories.
- Protect local plaintext staging. Encryption is applied to final payloads, then remote publication. Age or GPG are preferable to OpenSSL AES-256-CBC/PBKDF2 when authenticated encryption is required.
- Configure a separate MySQL restore target. Specify `--target` when restoring files because its CLI default is `/`. Restore from trusted archives and validate in a staging directory.
- SHA-256 detects accidental corruption, not replacement by an attacker who controls the manifest and archive. Test a downloaded remote copy and a full Zabbix restore.

## Common failures

| Symptom | Check |
| --- | --- |
| Auto-discovery fails | `server_config` and `Include=` paths, `DBName`, permissions, native `mysql.mode`. |
| Files backup has no source paths | Package paths changed or glob returned nothing; review `zabbix_files.paths`. |
| Diff/PITR unavailable | Source `log_bin`, `binlog_format = ROW`, required grants and unexpired binlogs. |
| Docker tools missing | Supply compatible client utilities in `binlog_container`. |
| Restore fails | Verify encryption key, manifest and target; do not retry on production source blindly. |
| Remote object unavailable | Check rclone config, bucket/prefix, remote completion manifest and Object Lock state. |

After suspected compromise, preserve evidence, isolate affected storage, rotate credentials and verify a clean restore on an independent host.
