# Jellyfin Automated Media Stack

A fully automated self-hosted media server stack running on Docker. Request a movie or TV show once — the system finds, downloads, adds subtitles, and streams it automatically.

---

## Quick Start
```bash
# 1. Create your stack folder
mkdir -p ~/media-stack && cd ~/media-stack

# 2. Create media folders
mkdir -p /mnt/ssd/jellyfin/media/Movies
mkdir -p /mnt/ssd/jellyfin/media/tv
mkdir -p /mnt/ssd/jellyfin/media/downloads

# 3. Add your Surfshark WireGuard credentials (see "VPN" below)
cp .env.example .env
nano .env

# 4. Start the stack
docker compose up -d

# 5. Fix Seerr permissions
sudo chown -R 1000:1000 ~/media-stack/seerr
sudo chmod -R 755 ~/media-stack/seerr
docker restart seerr
```

See the full guide in [jellyfin-media-stack-guide.md](./jellyfin-media-stack-guide.md) for complete configuration steps.

---

## Services

| Service | Purpose | Port | Web UI |
|---|---|---|---|
| Jellyfin | Stream movies & TV shows | 8096 | `http://YOUR_IP:8096` |
| Seerr | Request movies & TV shows | 5055 | `http://YOUR_IP:5055` |
| Radarr | Auto manage & download movies | 7878 | `http://YOUR_IP:7878` |
| Sonarr | Auto manage & download TV shows | 8989 | `http://YOUR_IP:8989` |
| Prowlarr | Search torrent indexers | 9696 | `http://YOUR_IP:9696` |
| qBittorrent | Download torrents (through the VPN) | 8080 | `http://YOUR_IP:8080` |
| Bazarr | Auto download subtitles | 6767 | `http://YOUR_IP:6767` |
| FlareSolverr | Bypass Cloudflare on indexers | 8191 | No UI |
| Gluetun | VPN tunnel for qBittorrent | — | No UI |

---

## How It Works
```
You -> Seerr -> Radarr/Sonarr -> Prowlarr -> qBittorrent -> Bazarr -> Jellyfin
      Request    Find it          Search       Download     Subtitles   Stream
```

1. You open Seerr and request a movie or TV show
2. Radarr (movies) or Sonarr (TV) searches Prowlarr for a torrent
3. Prowlarr queries your configured indexers (YTS, 1337x, etc.)
4. FlareSolverr bypasses any Cloudflare protection on indexers
5. qBittorrent downloads the torrent, with all its traffic going through the Gluetun VPN tunnel
6. Radarr/Sonarr renames and moves the file to your media folder
7. Bazarr automatically downloads subtitles for the new file
8. Jellyfin detects the new file and it appears in your library with subtitles

---

## VPN (Gluetun)

qBittorrent has no network of its own: it uses `network_mode: "service:gluetun"`, so every byte it sends goes through Gluetun's WireGuard tunnel to Surfshark. If the tunnel drops, Gluetun's firewall blocks the traffic rather than letting it fall back to your real IP.

1. In your Surfshark account go to **VPN -> Manual Setup -> Desktop or mobile -> WireGuard**, choose **I don't have a key pair**, name it and generate one. Copy the **private key**.
2. Pick any location and download its config file. Copy the IPv4 value on the `Address` line (e.g. `10.14.0.2/16`).
3. Put both in `.env` as `WIREGUARD_PRIVATE_KEY` and `WIREGUARD_ADDRESSES`. Optionally change `SERVER_COUNTRIES`.
4. Start the stack and check the tunnel:

```bash
# Gluetun should log the VPN's public IP and country once connected
docker logs gluetun 2>&1 | grep -i "public ip"

# Ask an IP-lookup service from inside the tunnel (qBittorrent shares this exact network).
# This must NOT be your home IP.
docker exec gluetun wget -qO- https://ipinfo.io
```

Notes:
- The qBittorrent Web UI port (8080) is published on the `gluetun` container, so the browser URL is unchanged.
- Other containers must use `http://gluetun:8080` for qBittorrent.
- Port 6881 is no longer published: incoming peer connections can't reach you through the VPN, and Surfshark has no port forwarding. Downloads still work over outgoing connections.
- Using another provider? Change `VPN_SERVICE_PROVIDER` and the credentials as described in the [Gluetun wiki](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers).

---

## Folder Structure
```
~/media-stack/
├── docker-compose.yml
├── .env                 <- your VPN credentials (never commit this)
├── .env.example         <- template for .env
├── update-media-stack.sh    <- pulls latest images & restarts the stack
├── README.md
├── jellyfin-media-stack-guide.md
├── jellyfin/
│   ├── config/          <- Jellyfin config, users, watch history
│   └── cache/           <- Jellyfin cache
├── prowlarr/            <- Prowlarr config
├── radarr/              <- Radarr config
├── sonarr/              <- Sonarr config
├── qbittorrent/         <- qBittorrent config
├── bazarr/              <- Bazarr config
├── seerr/               <- Seerr config
└── flaresolverr/        <- FlareSolverr config

/mnt/ssd/jellyfin/media/
├── Movies/              <- Final movie files with subtitles
├── tv/                  <- Final TV show files with subtitles
└── downloads/           <- Temporary download folder
```

---

## Internal Container URLs

When configuring services to talk to each other, always use container names:

| Connection | URL |
|---|---|
| Prowlarr -> Radarr | `http://radarr:7878` |
| Prowlarr -> Sonarr | `http://sonarr:8989` |
| Prowlarr -> FlareSolverr | `http://flaresolverr:8191` |
| Seerr -> Jellyfin | `http://jellyfin:8096` |
| Seerr -> Radarr | `http://radarr:7878` |
| Seerr -> Sonarr | `http://sonarr:8989` |
| Radarr -> qBittorrent | `http://gluetun:8080` |
| Sonarr -> qBittorrent | `http://gluetun:8080` |
| Bazarr -> Radarr | `http://radarr:7878` |
| Bazarr -> Sonarr | `http://sonarr:8989` |

Use your actual server IP only when accessing from your browser.

---

## Updating the Stack

`update-media-stack.sh` pulls the latest image for every service and recreates containers that changed, in the correct order (pull first, then up):

```bash
./update-media-stack.sh
```

Run it from `~/media-stack` (the folder containing `docker-compose.yml`). Make sure it's executable first:

```bash
chmod +x update-media-stack.sh
```

---

## Common Commands
```bash
# Start all services
docker compose up -d

# Update all services (pull latest images + recreate)
./update-media-stack.sh

# Stop all services
docker compose down

# Restart a single service
docker restart radarr

# View logs
docker logs radarr --tail 50

# Apply compose file changes
docker compose up -d --force-recreate

# Remove old/renamed containers
docker compose down --remove-orphans

# Check all running containers
docker ps

# Get qBittorrent temp password
docker logs qbittorrent | grep password

# Check the VPN IP qBittorrent is using (must not be your home IP)
docker exec gluetun wget -qO- https://ipinfo.io

# Check container network
docker network inspect media-stack_medianet
```

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Indexer test times out | DNS blocking — `dns: 8.8.8.8` in compose fixes this |
| Indexer blocked by Cloudflare | Add `flaresolverr` tag to that indexer in Prowlarr |
| Containers can't reach each other | All must be on `medianet` network (qBittorrent is reached through `gluetun`) |
| Seerr 404 sign in error | Use container name `jellyfin` not IP, port in its own field |
| Seerr permission denied / restart loop | `sudo chown -R 1000:1000 ~/media-stack/seerr` then restart |
| Radarr shows movies as missing (red) | Normal — check indexers synced and qBittorrent connected |
| Radarr can't import downloaded file | Ensure `/downloads` is mounted in Radarr volumes |
| Prowlarr sync button stuck | `docker restart prowlarr` |
| Radarr/Sonarr can't connect to qBittorrent | Use host `gluetun`, port `8080` — qBittorrent shares Gluetun's network, so `qbittorrent` no longer resolves |
| qBittorrent unreachable / no internet after Gluetun was restarted or updated | `docker compose up -d --force-recreate qbittorrent` (a plain `docker restart gluetun` leaves qBittorrent attached to the old network) |
| Gluetun keeps restarting / unhealthy | Check `WIREGUARD_PRIVATE_KEY` and `WIREGUARD_ADDRESSES` in `.env`, then `docker logs gluetun` |
| qBittorrent password unknown | `docker logs qbittorrent \| grep password` |
| Container name conflict on recreate | `docker compose down --remove-orphans` first |
| Bazarr not finding subtitles | Check provider credentials and language profile is set |
| Subtitles not showing in Jellyfin | Rescan library in Jellyfin Dashboard -> Libraries |

---

## Prerequisites

- Ubuntu Server 20.04 or later
- Docker installed
- At least 50GB free storage

### Install Docker
```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker
```

---

## Full Setup Guide

See [jellyfin-media-stack-guide.md](./jellyfin-media-stack-guide.md) for the complete step-by-step configuration of every service.

---

## Tips and Next Steps

- Invite users — Add family/friends in Seerr so they can request content
- Watchlists — Connect Radarr to IMDb or Trakt for fully automatic downloads
- 4K — Add a second Radarr instance dedicated to 4K with a separate quality profile
- TVDB metadata — Enable in Seerr settings for better TV/anime matching with Sonarr
- DNS Cache — Enable in Seerr network settings for large Jellyfin libraries

---

## Disclaimer

This stack is intended for downloading and streaming content you own or have
the right to access. Please respect copyright laws in your country.