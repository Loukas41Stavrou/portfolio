# Persistent storage

I use an NVMe drive for Ubuntu and two extra disks for application data. All three use ext4 for data. The EFI partition uses vfat.

| Device role | Observed partition capacity | Reported utilisation |
|---|---:|---:|
| System NVMe | 237.4 GiB | 80% |
| Additional SSD | 894.3 GiB | 56% |
| HDD | 1.8 TiB | 1% |

I keep Jellyfin's configuration, cache and media on the SSD, and the shared music library for Navidrome on the HDD. Immich mounts its library and PostgreSQL data from paths under my home directory. I haven't checked which physical disk backs those paths. Its machine-learning service uses a [named volume](#immich-model-cache). Crafty has separate bind mounts for configuration, logs, servers, imports and backups.

For the backup I actually checked, see the [AdGuard timer and archive](operations.md#adguard-backup-timer).

## Immich model cache

I checked the machine-learning service with `docker compose config`. These are the image, restart policy and mount from my setup.

```yaml
services:
  immich-machine-learning:
    image: ghcr.io/immich-app/immich-machine-learning:v3.1.0
    restart: always
    volumes:
      - model-cache:/cache
```

When Compose recreates the container and reuses `model-cache`, the cached models remain available at `/cache`.
