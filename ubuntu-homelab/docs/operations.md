# Operations and maintenance

## Startup checks on 1 December 2026

I checked the Ubuntu server shortly after it booted. Docker was enabled at startup and ten containers were running. Six used `unless-stopped` and four used `always`. The Pi had been up for about 32 hours. AdGuard used `unless-stopped`, and WireGuard was active and enabled at boot.

I still need to do a controlled reboot and check each service afterwards.

## Things to follow up

- The Ubuntu root filesystem reported 80% utilisation. I want to check what's taking up the space before moving anything.
- A legacy Crafty systemd unit is enabled and failed while the containerised deployment is running. I still need to check what depends on that unit.
- A custom timer's service returned success. I only checked its local status.

## Jellyfin bind-mount permissions

On 18 August 2025, Jellyfin failed during startup on the Ubuntu host.

| Stage | Incident details |
|---|---|
| Symptom | Jellyfin reported `Permission denied` when it tried to create `/config/log`. |
| Diagnosis | The container ran as UID and GID `1000:1000`. The host directories mounted at `/config` and `/cache` belonged to `root:root` and had mode `0755`. Only the owner had write permission, so Jellyfin could read the configuration directory but could not create the log directory inside it. |
| Proposed fix | Give the container user ownership of the two host directories dedicated to Jellyfin configuration and cache. I don't have a record of the command used. |
| Verification | Later application logs showed Jellyfin listening for connections and reporting `Startup complete`. |

## AdGuard backup timer

These are the settings I checked on the Pi on 1 December. [Timer screenshot](../evidence/screenshots/pi-adguard-backup-timer.png)

```ini
OnCalendar=Sun *-*-* 04:15:00
Persistent=true
RandomizedDelaySec=10m
```

The timer schedules the backup service for Sundays at 04:15 local time with up to ten minutes of random delay. If the timer was inactive through one or more scheduled runs, systemd schedules one catch-up activation when the timer becomes active again.

The timer activates `adguard-backup.service`. I checked what that service actually runs on the Pi.

```ini
ExecStart=/usr/local/sbin/adguard-backup
```

On 1 December, the Pi listed the previous activation at 04:18:46 EET on 29 November and the next at 04:17:46 EET on 6 December. The service reported `Result=success` and `ExecMainStatus=0`. The journal query returned no entries. The destination directory resolves to an ext4 filesystem on the Pi. I haven't verified a second copy on the Ubuntu server.

The script stops the AdGuard Compose stack while it archives `compose.yml`, `conf` and `work`. DNS clients that depend solely on this instance lose access to the resolver during that interval. Bash exits on a failed archive creation or listing. An exit trap attempts to restart the stack on failure. On the normal path the script renames the checked temporary file, starts the stack, then writes a SHA-256 checksum and assigns mode `0640` to both files.

Each successful pass through cleanup removes matching archives and checksum files aged at least 57 whole days (`find -mtime +56`). The script checks whether an archive can be listed. On 1 December, I [checked the retained 29 November archive](../evidence/2026-12-01.md#retained-adguard-backup). It matched its saved SHA-256 checksum and `tar` could list it. I haven't tried restoring AdGuard from it yet. [Sanitised backup script](adguard-backup-script.md)

## Commands I use to check the hosts

```bash
docker ps
docker stats --no-stream
systemctl --failed
systemctl list-timers --all
df -h
```

On the Pi, use `systemctl is-active wg-quick@wg0` and `systemctl is-enabled wg-quick@wg0` without exporting VPN keys.

