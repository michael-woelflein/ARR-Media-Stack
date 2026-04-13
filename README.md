# ARR Media Stack (Raspberry Pi)

This repository contains a Docker-based media automation stack designed to run on a Raspberry Pi. The setup uses a VPN container (Gluetun) to route download traffic securely while keeping the rest of the services accessible on the local network.

---

## Overview

This stack provides a complete self-hosted media solution including:

* Automated media downloading and management
* Indexer aggregation and management
* Subtitle management
* Media streaming server
* Request management interface

All download-related traffic is routed through a VPN container to ensure privacy.

---

## Services

| Service      | Description                                      |
| ------------ | ------------------------------------------------ |
| Gluetun      | VPN container acting as a secure network gateway |
| qBittorrent  | BitTorrent client routed through VPN             |
| Sonarr       | TV show management and automation                |
| Radarr       | Movie management and automation                  |
| Prowlarr     | Indexer manager                                  |
| Bazarr       | Subtitle management                              |
| Jellyfin     | Media server for streaming                       |
| Jellyseerr   | Media request management                         |
| FlareSolverr | Cloudflare bypass service                        |

---

## Architecture

The setup uses Gluetun as a network gateway. Selected containers share its network namespace:

* Gluetun handles all VPN traffic
* qBittorrent is fully routed through the VPN
* Sonarr, Radarr, Prowlarr, and Bazarr are also routed through the VPN
* Jellyfin and Jellyseerr run outside the VPN for direct local access

---

## Requirements

* Raspberry Pi (recommended: Raspberry Pi 4 or newer)
* Docker
* Docker Compose (v2, `docker compose` command)

---

## Installation

### 1. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

Log out and back in or reboot after installation.

---

### 2. Clone the repository

```bash
git clone git@github.com:michael-woelflein/ARR-Media-Stack.git
cd ARR-Media-Stack
```

---

### 3. Configure environment variables

Copy the example file:

```bash
cp .env.example .env
```

Edit the file:

```bash
nano .env
```

Provide the required values:

* VPN credentials
* VPN server hostname
* Timezone
* User and group IDs

Example:

```
VPN_USER=your_vpn_user
VPN_PASSWORD=your_vpn_password
VPN_SERVER=your_server_hostname

TZ=Europe/Berlin
PUID=1000
PGID=1000
```

---

### 4. Start the stack

```bash
docker compose up -d
```

---

### 5. Stop the stack

```bash
docker compose down
```

---

## Accessing Services

Replace `PI-IP` with the IP address of your Raspberry Pi.

| Service     | URL               |
| ----------- | ----------------- |
| Jellyfin    | http://PI-IP:8096 |
| Jellyseerr  | http://PI-IP:5055 |
| Sonarr      | http://PI-IP:8989 |
| Radarr      | http://PI-IP:7878 |
| Prowlarr    | http://PI-IP:9696 |
| Bazarr      | http://PI-IP:6767 |
| qBittorrent | http://PI-IP:8080 |

---

## Configuration Notes

### Download Client Setup

Inside Sonarr and Radarr, configure qBittorrent as follows:

* Host: `qbittorrent`
* Port: `8080`

Do not use `localhost`, as the services run in separate containers.

---

### Volume Layout

All persistent data is stored under `/opt/data`:

```
/opt/data/
├── configs/
├── downloads/
├── media/
│   ├── movies/
│   └── tv/
```

Ensure proper permissions for the configured `PUID` and `PGID`.

---

## Security Considerations

* The `.env` file is not included in the repository and must never be committed
* All sensitive credentials should be stored only in `.env`
* If credentials are exposed, rotate them immediately
* VPN routing ensures download traffic is isolated from the host network

---

## Troubleshooting

### Check running containers

```bash
docker compose ps
```

---

### View logs

```bash
docker compose logs -f
```

---

### Check VPN status

```bash
docker compose logs -f gluetun
```

---

### Restart the stack

```bash
docker compose down
docker compose up -d
```

---

## Notes

* This setup is intended for personal or home lab environments
* Performance may vary depending on Raspberry Pi model and storage speed
* Additional optimizations (such as separating VPN routing) can be applied if needed

---

## License

This repository is provided as-is without warranty. Use at your own risk.
