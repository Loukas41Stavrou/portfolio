# AdGuard Home backup script

The Pi's weekly backup service runs this Bash script. In this copy I replaced my directory paths with two required environment variables and used a placeholder for the backup group. The commands run in the same order as on the Pi. This copy passed a Bash syntax check.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

source_dir="${ADGUARD_SOURCE_DIR:?}"
backup_dir="${ADGUARD_BACKUP_DIR:?}"
timestamp="$(date +%Y%m%d-%H%M%S)"
temporary_file="$backup_dir/adguard-full-$timestamp.tar.gz.tmp"
backup_file="$backup_dir/adguard-full-$timestamp.tar.gz"

mkdir -p "$backup_dir"
cd "$source_dir"

restart_adguard() {
    docker compose start >/dev/null 2>&1 || true
}
trap restart_adguard EXIT

docker compose stop
tar -czf "$temporary_file" compose.yml conf work
tar -tzf "$temporary_file" >/dev/null
mv "$temporary_file" "$backup_file"

docker compose start
trap - EXIT

sha256sum "$backup_file" > "$backup_file.sha256"
chgrp backup-readers "$backup_file" "$backup_file.sha256"
chmod 640 "$backup_file" "$backup_file.sha256"

find "$backup_dir" -type f -name 'adguard-full-*.tar.gz' -mtime +56 -delete
find "$backup_dir" -type f -name 'adguard-full-*.tar.gz.sha256' -mtime +56 -delete

echo "Verified backup created: $backup_file"
```
