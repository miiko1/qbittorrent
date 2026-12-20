# qbittorrent

qBittorrent running behind [Gluetun](https://github.com/qmcgaw/gluetun) (WireGuard VPN) — all traffic,
including the web UI, goes out through the VPN tunnel.

Deployed as a Docker Compose stack (originally a Dockhand stack on the homelab Docker host).

## Services

| Service      | Image                             | Notes                                                        |
|--------------|-----------------------------------|--------------------------------------------------------------|
| `gluetun`    | `qmcgaw/gluetun:latest`           | WireGuard client, `NET_ADMIN` + `/dev/net/tun`               |
| `qbittorrent`| `lscr.io/linuxserver/qbittorrent:5.3.1` | Shares gluetun's network (`network_mode: service:gluetun`) |

- Web UI: `http://<host>:${host_port}` (qBittorrent listens on 8080 inside gluetun's network namespace)
- Volumes: `qbittorrent_data` → `/config`, `SynologyNAS` (external, NAS-backed) → `/downloads`
- Logging: JSON file, 10m × 3 rotation (via `x-default-logging` anchor)

## Configuration

All configuration comes from a `.env` file next to `compose.yaml`:

```dotenv
host_port=8080                  # host port for the web UI
VPN_SERVICE_PROVIDER=protonvpn  # any provider supported by gluetun
VPN_TYPE=wireguard
WIREGUARD_PRIVATE_KEY=...       # your WireGuard private key
SERVER_COUNTRIES=Switzerland    # e.g.
SERVER_CITIES=Zurich            # e.g.
FIREWALL_OUTBOUND_SUBNETS=192.168.1.0/24  # LAN subnets reachable from the container
TZ=Europe/Zurich
```

## Deploy

```bash
docker compose up -d
```

Or with [Dockhand](https://dockhand.pro): create an internal stack pointing at this repo
(Dockhand can pull compose files from git).

## Notes

- `TORRENTING_PORT=6881` is set inside qBittorrent, but the compose does not publish it
  through gluetun — inbound connections won't work until you add a `6881:6881` port mapping
  to the `gluetun` service.
- The qBittorrent container runs as `root` (`PUID=0`/`PGID=0`) with `restart: unless-stopped`.