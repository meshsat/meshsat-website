---
description: "Install MeshSat Bridge with the installer or Docker Compose, including manual setup and air-gapped deployment."
---

# Installation

## Requirements

- 64-bit Linux: Ubuntu 22.04 or later, Debian 12 or later, or Raspberry Pi OS (64-bit). No
  particular Raspberry Pi OS release is required, only the 64-bit edition: the installer stops
  on a 32-bit system, which includes 32-bit Raspberry Pi OS on a Pi 4 or 5 even though its
  kernel reports `aarch64`
- ARM64 (aarch64) or x86_64 architecture
- 2 GB+ RAM, 4 GB+ disk
- Docker (installed automatically if missing)
- Root or sudo access

## Quick Install

```bash
curl -fsSL https://get.meshsat.net | sudo bash
```

The script installs into `/meshsat`. Reruns preserve an existing `docker-compose.yml`.
To replace it deliberately, download and inspect the script, then run
`sudo bash meshsat-install.sh --replace-config`; it first makes a dated configuration backup.
When migrating an old named volume, the installer stops its containers, verifies a staged
copy and keeps the original volume. Success is reported only after the Bridge health check passes.

The standard configuration stores data in `/meshsat/data`. Custom Compose files define
their own storage and networking. After it finishes, follow the
[quick start](/guide/quick-start) to connect a radio and verify a message.

## Manual Setup

```bash
sudo mkdir -p /opt/meshsat && cd /opt/meshsat
```

Create `docker-compose.yml`:

```yaml
services:
  meshsat:
    image: ghcr.io/meshsat/meshsat:latest
    container_name: meshsat
    restart: unless-stopped
    privileged: true
    network_mode: host
    environment:
      - MESHSAT_MODE=direct
      - MESHSAT_PORT=6050
      - MESHSAT_DB_PATH=/data/meshsat.db
    volumes:
      - meshsat-data:/data
      - /dev:/dev
      - /sys:/sys:ro

volumes:
  meshsat-data:
```

```bash
docker compose up -d
```

## Air-Gapped Install

On a machine with internet:

```bash
docker pull ghcr.io/meshsat/meshsat:latest
docker save ghcr.io/meshsat/meshsat:latest | gzip > meshsat-latest.tar.gz
```

Transfer to target, then:

```bash
docker load < meshsat-latest.tar.gz
docker compose up -d
```

## Update

Use the directory containing your Compose file. The quick installer uses `/meshsat`; the
manual example above uses `/opt/meshsat`.

```bash
cd /meshsat
sudo docker compose pull
sudo docker compose up -d
```

For a manual install, use `cd /opt/meshsat` instead.

## What an update or a reinstall keeps

Everything the Bridge knows is in its data folder (`/meshsat/data` for the quick installer): the
database with your messages, rules and settings, and with them the **Hub connection** (the
address, the broker login and the certificate you entered or scanned). An update keeps that
folder. So does running the installer again: it keeps an existing `docker-compose.yml` and an
existing data folder.

The Hub connection is lost when the data folder is: a new SD card, a fresh operating system, a
deleted `/meshsat/data`, or a new Compose file that points at different storage. The Bridge then
starts empty and the Hub shows the kit offline. Put the connection back from the Hub: **Kits**,
your kit, **Show setup QR**, or issue a new login and certificate there
([Connect a bridge](/hub/connect-a-bridge)). Before you rebuild a kit, copy `/meshsat/data`
somewhere safe with the Bridge stopped, and copy it back afterwards.

## Going back to an earlier Bridge version

There is no downgrade command, and the database is the reason: an update may add to the
database's structure, and an earlier Bridge does not undo that. It does not check for it either,
so an earlier version started on a newer database is untested and may misbehave. Going back
safely therefore means going back with the database from before the update.

Before an update, note the image you are running and copy the data with the Bridge stopped:

```bash
cd /meshsat
sudo docker inspect --format '{{.Image}}' meshsat      # the image id you are on
sudo docker compose stop
sudo cp -a data data.before-update
sudo docker compose start
```

To go back, stop the Bridge, put that copy in place and pin the image:

```bash
cd /meshsat
sudo docker compose stop
sudo mv data data.after-update && sudo cp -a data.before-update data
```

Then set `image:` in `docker-compose.yml` to the earlier build and start it. Every build is also
published under its own tag, `ghcr.io/meshsat/meshsat:<commit>`, beside `latest`; the image id
you noted works too, as long as that image is still on the machine.

```bash
sudo docker compose up -d
```

What was received or sent after the update is in `data.after-update`, not in the copy you went
back to. Set `image:` back to `latest` when you want updates again.
