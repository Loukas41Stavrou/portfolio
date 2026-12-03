# Ubuntu home lab

I run my applications on an Ubuntu server and keep DNS and WireGuard on a Raspberry Pi. That split matters at home. If I shut down the Ubuntu machine, my devices can still use AdGuard Home and I can still connect to the Pi from my phone.

![Home network showing the Raspberry Pi and Ubuntu server](architecture/topology.svg)

| | Ubuntu server | Raspberry Pi |
|---|---|---|
| Hardware | Intel Core i5-10400F (6 cores / 12 threads) | Raspberry Pi 4 Model B |
| Memory | About 16 GB | About 2 GB |
| Operating system | Ubuntu 24.04 LTS | Debian 13 |
| Storage | NVMe, SSD, HDD | About 64 GB microSD |
| Runtime | Docker and Compose | Docker, native WireGuard |

## What runs here

I use Docker Compose for services including Immich, which runs its server, machine-learning service, PostgreSQL and Valkey in separate containers. Jellyfin keeps its media on the SSD, and Navidrome uses the HDD for music. I manage the Ubuntu machine over SSH. [Storage layout and container mounts](docs/storage.md)

On the Pi, I chose HaGeZi Multi PRO after comparing DNS blocklists. To check the setup, I ran a lookup from Windows and found the same request in AdGuard's query log. I tested WireGuard separately by turning off Wi-Fi on my phone and opening the private dashboard over mobile data. [DNS setup](architecture/topology.md#dns-filtering-on-the-raspberry-pi) · [WireGuard setup and test](architecture/topology.md#wireguard-remote-access)

## Backups and troubleshooting

A systemd timer backs up AdGuard every Sunday. I checked the SHA-256 checksum of the 29 November archive and could list its contents with `tar`. I still need to test a restore and check how the services recover after a controlled reboot. [Backup timer and script](docs/operations.md#adguard-backup-timer)

One issue I ran into was Jellyfin failing to create `/config/log`. The host directory was owned by root, while the container ran as UID 1000. The incident notes include the permissions I found and the later log showing a successful startup. [Jellyfin troubleshooting](docs/operations.md#jellyfin-bind-mount-permissions)

[Network diagram and configuration](architecture/topology.md) · [Service checks and screenshots from 1 December](evidence/2026-12-01.md)
