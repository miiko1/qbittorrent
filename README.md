# qbittorrent

qBittorrent running behind [Gluetun](https://github.com/qmcgaw/gluetun) (WireGuard VPN) — all
traffic, including the web UI, goes out through the VPN tunnel. The torrent client itself has no
VPN awareness; Gluetun provides the tunnel and a kill-switch firewall so nothing leaks if the
tunnel drops. Served at **qbittorrent.miikonet.net** (Caddy → `192.168.1.50:8080`). Deployed as a
Dockhand git stack on the homelab Docker host.

## Services

| Service      | Image                             | Notes                                                        |
|--------------|-----------------------------------|--------------------------------------------------------------|
| `gluetun`    | `qmcgaw/gluetun:latest`           | WireGuard client, `NET_ADMIN` + `/dev/net/tun`               |
| `qbittorrent`| `lscr.io/linuxserver/qbittorrent:5.3.1` | Shares gluetun's network (`network_mode: service:gluetun`) |

## Architecture

```
Caddy (qbittorrent.miikonet.net) ──> 192.168.1.50:$host_port ──> gluetun netns:8080 (qBittorrent web UI)
                                                                    │ WireGuard tunnel
internet <──────────────────────────────────────────────────────────┘
LAN (FIREWALL_OUTBOUND_SUBNETS) <── allowed directly from the container
Volumes: qbittorrent_data -> /config   SynologyNAS (external, NAS-backed) -> /downloads
```

qBittorrent runs in gluetun's network namespace — it has no ports of its own; everything
(8080 web UI, 6881 torrenting) hangs off the gluetun service.

- Web UI: `http://<host>:${host_port}` (qBittorrent listens on 8080 inside gluetun's network namespace)
- Volumes: `qbittorrent_data` → `/config`, `SynologyNAS` (external, NAS-backed) → `/downloads`
- Logging: JSON file, 10m × 3 rotation (via `x-default-logging` anchor)

## Prerequisites

- Docker Engine + Compose v2; `NET_ADMIN` capability + `/dev/net/tun` on the host (standard Linux).
- A WireGuard-capable VPN account (protonvpn here) and a generated WireGuard keypair:

```bash
cd /etc/wireguard 2>/dev/null || mkdir -p wg && cd wg
wg genkey | tee privatekey | wg pubkey > publickey   # private key goes in .env
```

- The external `SynologyNAS` volume must exist on the host (NAS-backed `/downloads` target):
  `docker volume create SynologyNAS` (then mount/export the NAS share into it).
- Optional: reverse proxy + DNS for remote UI access.

## Configuration

All configuration comes from a `.env` file next to `compose.yaml`:

| Variable | Purpose | Example | Notes |
| --- | --- | --- | --- |
| `host_port` | host port for the web UI | `8080` | published on the gluetun service |
| `VPN_SERVICE_PROVIDER` | gluetun provider | `protonvpn` | any provider gluetun supports |
| `WIREGUARD_PRIVATE_KEY` | WireGuard private key | from `wg genkey` | keep out of git |
| `SERVER_COUNTRIES` | server country filter | `Australia` | |
| `SERVER_CITIES` | server city filter | `Perth` | |
| `FIREWALL_OUTBOUND_SUBNETS` | LAN subnets reachable from the container | `192.168.1.0/24` | lets the UI/torrents talk to LAN hosts |
| `TZ` | timezone | `Australia/Perth` | |

## Setup from scratch

### 1. Directory layout

```
qbittorrent/
├── compose.yaml
├── .env              # VPN key + settings — not committed
└── .env.example
```

### 2. compose.yaml

```yaml
name: qbittorrent #names the stack

x-default-logging: &default-logging
  driver: local
  options:
    max-size: "10m"
    max-file: "3"

services:
  gluetun:
    image: qmcgaw/gluetun:latest
    restart: unless-stopped

    cap_add:
      - NET_ADMIN

    ports:
      - $host_port:8080

    environment:
      - VPN_SERVICE_PROVIDER=$VPN_SERVICE_PROVIDER
      - VPN_TYPE=wireguard
      - WIREGUARD_PRIVATE_KEY=$WIREGUARD_PRIVATE_KEY
      - SERVER_COUNTRIES=$SERVER_COUNTRIES
      - SERVER_CITIES=$SERVER_CITIES
      - FIREWALL_OUTBOUND_SUBNETS=$FIREWALL_OUTBOUND_SUBNETS #e.g 192.168.1.0/24
    devices:
      - /dev/net/tun:/dev/net/tun

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:5.3.1
    restart: unless-stopped

    user: root
    network_mode: service:gluetun

    environment:
      - PUID=0
      - PGID=0
      - TZ=$TZ #Country/City format
      - WEBUI_PORT=8080
      - TORRENTING_PORT=6881

    volumes:
      - qbittorrent_data:/config
      - SynologyNAS:/downloads

volumes:
  qbittorrent_data:
  SynologyNAS:
    external: true # pre-existing NAS-backed volume on the Docker host
```

### 3. Start

```bash
cp .env.example .env   # then fill in WIREGUARD_PRIVATE_KEY etc.
docker compose config
docker compose up -d
docker compose logs -f gluetun   # wait for "WireGuard connected"
```

## Usage

- **Web UI**: `https://qbittorrent.miikonet.net` (or `http://<host>:8080`). Default LinuxServer
  creds: `admin`/`adminadmin` — change them immediately (Options → WebUI). Set the download path
  to `/downloads` (the NAS-backed volume).
- **API**: qBittorrent's Web API at `/api/v2/...` (verified live). Log in to get a session cookie
  (SID), then call anything:

```bash
BASE=https://qbittorrent.miikonet.net
# login (cookie jar keeps the SID)
curl -s -c /tmp/qbt.jar -X POST "$BASE/api/v2/auth/login" -d "username=admin&password=<pass>"
# list torrents
curl -s -b /tmp/qbt.jar "$BASE/api/v2/torrents/info"
# add a magnet
curl -s -b /tmp/qbt.jar -X POST "$BASE/api/v2/torrents/add" --data-urlencode "urls=magnet:..."
```

- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d
docker compose logs -f gluetun qbittorrent
```

## Healthchecks & troubleshooting

- Gluetun ships its own healthcheck (shows `healthy` in `docker compose ps`); qBittorrent has
  none — watch its logs.
- **Web UI unreachable**: first check `docker compose logs gluetun` — if the tunnel is down the
  firewall blocks everything (that's the kill switch). `docker compose restart gluetun` re-establishes.
- **Downloaded files landing on the wrong disk**: `/downloads` is the external `SynologyNAS`
  volume; confirm the NAS mount is live on the host.
- **LAN hosts can't reach the UI/downloads**: add their subnets to `FIREWALL_OUTBOUND_SUBNETS`.

## Notes

- `TORRENTING_PORT=6881` is set inside qBittorrent, but the compose does not publish it
  through gluetun — inbound connections won't work until you add a `6881:6881` port mapping
  to the `gluetun` service (and your VPN provider supports port forwarding).
- The qBittorrent container runs as `root` (`PUID=0`/`PGID=0`) with `restart: unless-stopped`.
- **Deploy here**: Dockhand git stack; the 7 env vars live in Dockhand's stack env store
  (materialized as `.env.dockhand` in the stack dir). The old internal stack and bind-mounted
  appdata were migrated to the named volume `qbittorrent_qbittorrent_data` on 2026-12-20.

## Operations

- **Migration history (2026-12-20)**: moved from a Dockhand *internal* stack to this git stack
  (`miikonet/qbittorrent`). Bind-mounted appdata (`/path/to/qbittorrent/appdata`) was migrated to
  the named volume `qbittorrent_qbittorrent_data` — all 186 torrents intact. Image pinned from
  `:latest` to `lscr.io/linuxserver/qbittorrent:5.3.1` (the previously-running version). Full
  backup of the old state: `/home/<user>/backups/qbittorrent-migration-20261220` on the Docker
  host.
- **Containers**: `qbittorrent-qbittorrent-1` + `qbittorrent-gluetun-1` (Dockhand naming).
- **Upgrades**: `docker compose pull && docker compose up -d`; gluetun is `latest` (review its
  release notes), qBittorrent is pinned — bump the tag deliberately.
- **This repo is the public `miikonet/qbittorrent`**; the older `qbittorrent-with-gluetun` repo is
  a separate, unrelated stack — don't mix configs between them.