# Electrs Docker Images

[![Tests](https://img.shields.io/github/actions/workflow/status/anym001/docker-electrs/ci.yml?label=Tests)](https://github.com/anym001/docker-electrs/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/anym001/docker-electrs/blob/HEAD/LICENSE)
[![Release](https://img.shields.io/github/v/release/anym001/docker-electrs?label=Release)](https://github.com/anym001/docker-electrs/releases)
[![GHCR](https://img.shields.io/badge/GHCR-docker--electrs-2496ED?logo=docker&logoColor=white)](https://github.com/anym001/docker-electrs/pkgs/container/docker-electrs)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-docker--electrs-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/anym001/docker-electrs)

**Connect your Electrum wallet to your own Bitcoin node instead of someone else's server.**
[Electrs](https://github.com/romanz/electrs) indexes the blockchain from your Bitcoin
Core node and answers wallet requests from it.

## Features

- **Up to date:** new electrs releases are detected and built automatically, starting
  from v0.11.0
- **Verified:** built from source, from the signed upstream release tag
- **Security updates:** the newest release is rebuilt when its base image or a Debian
  package gets a security fix
- **No RPC password needed:** logs in to Bitcoin Core with its cookie file
- **Small attack surface:** runs as a non-root user on `debian:stable-slim`
- **Fits your file permissions:** `PUID`, `PGID` and `UMASK` are configurable
- **Metrics (optional):** Prometheus endpoint

## Requirements

- A running Bitcoin Core node, for example
  [docker-bitcoind](https://github.com/anym001/docker-bitcoind). It must not be pruned.
- RPC port (8332) and P2P port (8333) must be reachable by Electrs
- A `.cookie` authentication file must be mounted into `/home/electrs/.bitcoin`
- A configuration file `/data/electrs.toml` must be provided by the user

## Quick start

Images are published to **GHCR** and **Docker Hub** — use whichever you prefer:

```
docker pull ghcr.io/anym001/docker-electrs:<version>
docker pull anym001/docker-electrs:<version>      # Docker Hub
```

Minimal example:

```
docker run -d \
  --name electrs \
  -p 50001:50001 \
  -v /path/to/bitcoin/electrs:/data \
  -v /path/to/bitcoin/bitcoind:/home/electrs/.bitcoin \
  ghcr.io/anym001/docker-electrs:<version>
```

With permissions mapping:

```
docker run -d \
  --name electrs \
  -e PUID=1000 \
  -e PGID=1000 \
  -e UMASK=002 \
  -p 50001:50001 \
  -p 4224:4224 \
  -v /path/to/bitcoin/electrs:/data \
  -v /path/to/bitcoin/bitcoind:/home/electrs/.bitcoin \
  ghcr.io/anym001/docker-electrs:<version>
```

Tags:

- `<version>` — e.g., 0.11.0 (always built for each release)
- `latest` — points to the latest official release

## Configuration

You must create a configuration file inside your mounted directory:

```
/path/to/bitcoin/electrs/electrs.toml
```

Inside the container this becomes:

```
/data/electrs.toml
```

Example:

```
network = "bitcoin"
daemon_rpc_addr = "bitcoind:8332"
daemon_p2p_addr = "bitcoind:8333"
daemon_auth = "/home/electrs/.bitcoin/.cookie"
db_dir = "/data/db"
electrum_rpc_addr = "0.0.0.0:50001"
```

### Environment variables

| Variable | Description                                                   |
| :------- | :------------------------------------------------------------ |
| `PUID`   | Container user UID (maps to host UID). Default: 99            |
| `PGID`   | Container group GID (maps to host GID). Default: 100          |
| `UMASK`  | Default file creation mask inside the container. Default: 002 |

### Volumes

| Container Path           | Purpose                                              |
| :----------------------- | :--------------------------------------------------- |
| `/data`                  | Electrs data directory (index database, config file) |
| `/home/electrs/.bitcoin` | Bitcoin Core data directory (cookie auth file)       |

### Ports

| Port        | Description                   |
| :---------- | :---------------------------- |
| `50001/tcp` | Electrum RPC port             |
| `4224/tcp`  | Prometheus metrics (optional) |

## Security

This image is designed with safety in mind:

- Runs as non-root user `electrs`
- Uses minimal base image (`debian:stable-slim`)
- No unnecessary packages installed
- Ensures safe access to the mounted volume using `PUID`, `PGID`, and `UMASK`

## Automated builds

1. `release-check.yml` workflow:
   - Checks all official Electrs releases
   - Determines which releases are missing in this repository
   - Triggers `build-docker.yml` for missing releases
   - Passes `LATEST=true` for the newest release

2. `build-docker.yml` workflow:
   - Builds electrs from the signed upstream release tag
   - Records the runtime base image (`debian:stable-slim`) digest as image labels
   - Always rebuilds the runtime stage (`apt-get upgrade` pulls in current Debian
     security fixes); the cargo build stage stays cached
   - Pushes Docker images to GHCR and Docker Hub
   - Creates a GitHub Release for each version (not for rebuilds)

3. `image-freshness.yml` workflow (shared logic in
   [anym001/ci-workflows](https://github.com/anym001/ci-workflows)):
   - Triggers a rebuild of the newest release when the runtime base image was
     refreshed upstream or Debian security updates are pending inside the image
   - A rebuild overwrites the version and `latest` tags

Both checks are dispatched by an external scheduler rather than by GitHub's cron,
which GitHub disables after 60 days of repository inactivity.

## Contributing

Bug reports and pull requests are welcome. Start with
[CONTRIBUTING.md](https://github.com/anym001/docker-electrs/blob/HEAD/CONTRIBUTING.md).
Please report security issues privately, as described in
[SECURITY.md](https://github.com/anym001/docker-electrs/blob/HEAD/SECURITY.md).

## License

[MIT](https://github.com/anym001/docker-electrs/blob/HEAD/LICENSE). You may use, change and share the
contents of this repository (Dockerfile, scripts and workflows).

The images package [electrs](https://github.com/romanz/electrs) unmodified, compiled from
source. It has its own MIT license, and all upstream copyrights and trademarks remain
with their respective owners.

Copyright (C) 2025 anym001

---

Built with [Claude Code](https://claude.com/claude-code)
