# Installation

Atlas is a single Go binary plus its `templates/` and `static/` directories. It uses an embedded SQLite database, so no external database server is needed. All persistent data lives in `~/.atlas/`:

| Path | Purpose |
|------|---------|
| `~/.atlas/atlas.db` | SQLite database |
| `~/.atlas/session.key` | Session signing and encryption key (generated on first run) |
| `~/.atlas/cert.pem`, `~/.atlas/key.pem` | TLS certificate and key (self-signed, generated on first run if absent) |
| `~/.atlas/uploads/<project>/` | Uploaded scan files |
| `~/.atlas/exports/<project>/` | Generated exports |

> Back up `~/.atlas/` to back up everything. Keep `session.key` with the database: the saved ngrok auth token is encrypted with it, and replacing the key also logs everyone out.

---

## Docker

Requires Docker and Docker Compose.

```bash
git clone https://github.com/waffl3ss/Atlas.git
cd Atlas
sudo docker compose up -d
```

Atlas is then available at **https://localhost** (host port 443 mapped to container port 8443).

### Data directory

`docker-compose.yml` bind-mounts `/home/${SUDO_USER}/.atlas` into the container. `SUDO_USER` is set automatically when you run `sudo docker compose up`, so data lands in the invoking user's home directory.

If you are not using `sudo`, edit the volume line:

```yaml
volumes:
  # Default - works with sudo:
  - /home/${SUDO_USER}/.atlas:/home/atlas/.atlas

  # Running as root without sudo:
  - /root/.atlas:/home/atlas/.atlas

  # Rootless Docker as a specific user:
  - /home/YOUR_USERNAME/.atlas:/home/atlas/.atlas
```

### Changing the port

```yaml
ports:
  - "443:8443"   # change 443 to whatever you need
```

### Useful commands

```bash
sudo docker compose down       # stop
sudo docker compose logs -f    # follow logs
sudo docker compose up -d --build   # rebuild after pulling updates
```

---

## From Source

Requires Go 1.24 or later.

```bash
git clone https://github.com/waffl3ss/Atlas.git
cd Atlas
make build
./atlas
```

Or run without building a binary:

```bash
make run
```

Atlas serves HTTPS on port **8443**: `https://localhost:8443`.

### Makefile targets

| Target | Description |
|--------|-------------|
| `make build` | Build for the current OS/arch |
| `make run` | Run with `go run` |
| `make linux` / `make linux-amd64` / `make linux-arm64` | Linux builds |
| `make darwin` / `make darwin-amd64` / `make darwin-arm64` | macOS builds |
| `make windows` / `make windows-amd64` / `make windows-arm64` | Windows builds |
| `make build-all` | Every platform |
| `make clean` | Remove built binaries |

The version string is stamped into the binary from the Makefile `VERSION` variable. Override it with `make build VERSION=v1.2.3` if needed.

> Atlas loads `templates/` and `static/` relative to its working directory. Run the binary from the repository root, or copy both directories next to it.

---

## Systemd Service

**1. Build:**

```bash
make linux-amd64        # or linux-arm64
```

**2. Create the service user and install files:**

```bash
sudo useradd -r -m -d /home/atlas -s /usr/sbin/nologin atlas
sudo mkdir -p /opt/atlas
sudo cp atlas-linux-amd64 /opt/atlas/atlas
sudo cp -r templates/ /opt/atlas/templates/
sudo cp -r static/ /opt/atlas/static/
sudo chown -R atlas:atlas /opt/atlas
```

**3. Install and start the unit:**

```bash
sudo cp atlas.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now atlas
```

**4. Logs:**

```bash
journalctl -u atlas -f
```

---

## TLS Certificates

By default Atlas generates a self-signed certificate on first launch. To use your own:

- Place `cert.pem` and `key.pem` in `~/.atlas/` before starting Atlas, **or**
- Point to them with environment variables:

```bash
ATLAS_TLS_CERT=/path/to/cert.pem ATLAS_TLS_KEY=/path/to/key.pem ./atlas
```

For Docker, add the variables under `environment:` in `docker-compose.yml`. For systemd, add `Environment=` lines to the unit. You can also put a reverse proxy (nginx, Caddy) in front of Atlas for a publicly trusted certificate.

---

## Default Credentials

On first launch Atlas creates:

- **Username:** `admin`
- **Password:** `admin`

Change this immediately from the admin user management page (see [Administration](Administration)).

---

## Upgrading

1. Stop Atlas.
2. Back up `~/.atlas/`.
3. Pull the new code and rebuild (or `docker compose up -d --build`).
4. Start Atlas. Database migrations run automatically at startup and print a `Migration applied:` line for each one.

### Upgrading to v1.1.0

v1.1.0 replaces the single per-host `tag` field with multi-tag support. On first start, the `migrate_host_tags` migration moves every existing tag into the new tag table and splits comma-separated values into separate tags (for example, `web, dmz` becomes `web` and `dmz`). No action is required.
