# Logical topology

```mermaid
flowchart TD
    WAN[Internet] --- LAN[Home router / LAN]
    LAN --- PI[Raspberry Pi 4 / Debian 13]
    LAN --- PC[Ubuntu 24.04 application host]
    PI --- VPN[WireGuard VPN]
    PI --- DNS[AdGuard Home container]
    PI --- TIMER[Scheduled DNS configuration backup]
    PC --- DOCKER[Docker / Compose]
    DOCKER --- IMM[Immich: server, ML, PostgreSQL, Valkey]
    DOCKER --- MEDIA[Media and game services]
    PC --- OPS[systemd / firewalld / SSH]
    PC --- DISKS[NVMe / SSD / HDD]
```

I leave the Pi on when I shut down the Ubuntu server. DNS and the VPN both depend on that one Pi. The diagram shows where I run each service.

## DNS filtering on the Raspberry Pi

In August 2026 I compared a few blocklists and switched from the AdGuard DNS filter and OISD Big to **HaGeZi Multi PRO**. I wanted to block ads and trackers without breaking sites I use. With one list enabled, I also know which list to check when a site stops working. I kept the old lists disabled so I could switch back. HaGeZi describes PRO as its balanced tier. [HaGeZi list comparison](https://github.com/hagezi/dns-blocklists#-multi-cleans-up-the-internet-and-protects-your-privacy)

After the switch I tested five domains. The lookups returned `0.0.0.0` for four of them. The fifth resolved normally. On 2 December 2026, AdGuard Home showed HaGeZi Multi PRO as the only enabled list, with 224,010 rules. The AdGuard DNS filter, AdAway Default Blocklist and OISD were disabled.

| AdGuard Home setting | Configuration observed on 2 December 2026 |
|---|---|
| Upstream DNS | `https://dns10.quad9.net/dns-query` over DNS-over-HTTPS. AdGuard Home applies the local blocklist. This Quad9 endpoint has malware blocking disabled. |
| Fallback DNS | `https://dns11.quad9.net/dns-query` over DNS-over-HTTPS, configured for use if the upstream fails to respond. Quad9 enables malware blocking and EDNS Client Subnet on this endpoint. |
| Bootstrap DNS | Quad9 IPv4 and IPv6 resolvers provide the initial hostname lookups for the encrypted upstreams. |

[Quad9 resolver profiles](https://quad9.net/service/service-addresses-and-features/) · [Windows DNS lookup and AdGuard query-log check](../evidence/2026-12-01.md#windows-dns-lookup)

## WireGuard remote access

I turned off Wi-Fi on my phone and connected to WireGuard over mobile data. I saw a fresh handshake, then opened the private AdGuard Home dashboard to check that I could actually reach it. [Recorded mobile test](../evidence/2026-12-01.md#wireguard-remote-access)

The [illustrative client profile](../examples/wireguard/client.example.conf) shows a minimal split tunnel for this use case. Its `AllowedIPs` entry routes one dashboard address through the tunnel. Replace the placeholders locally and register the client’s public key and tunnel address on the Pi before use. I haven't included my phone's live routes or DNS settings here.
