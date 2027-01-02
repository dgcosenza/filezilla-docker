# FileZilla - Hardened Debian 13 (trixie-slim) Container Image

[![Daily CI](https://github.com/dgcosenza/filezilla-docker/actions/workflows/daily.yml/badge.svg)](https://github.com/dgcosenza/filezilla-docker/actions/workflows/daily.yml)
[![OpenSSF Scorecard Workflow](https://github.com/dgcosenza/filezilla-docker/actions/workflows/scorecard.yml/badge.svg)](https://github.com/dgcosenza/filezilla-docker/actions/workflows/scorecard.yml)
[![Gitleaks Secret Scan](https://github.com/dgcosenza/filezilla-docker/actions/workflows/gitleaks.yml/badge.svg)](https://github.com/dgcosenza/filezilla-docker/actions/workflows/gitleaks.yml)
[![Public Content Check](https://github.com/dgcosenza/filezilla-docker/actions/workflows/public-check.yml/badge.svg)](https://github.com/dgcosenza/filezilla-docker/actions/workflows/public-check.yml)
[![Static Security](https://github.com/dgcosenza/filezilla-docker/actions/workflows/static-security.yml/badge.svg)](https://github.com/dgcosenza/filezilla-docker/actions/workflows/static-security.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dgcosenza/filezilla-docker/badge)](https://scorecard.dev/viewer/?uri=github.com/dgcosenza/filezilla-docker)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17264/badge)](https://www.bestpractices.dev/projects/17264)

[![Trivy + Grype CVEs](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Ffilezilla%2Fcves.json&logo=trivy&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/security/code-scanning)
[![Supply Chain: Cosign + SLSA L3 + SBOM](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Ffilezilla%2Fsupply-chain.json)](https://github.com/dgcosenza/filezilla-docker/attestations)
[![Rootless Runtime](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Ffilezilla%2Frootless.json&logo=linux&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/blob/main/Dockerfile)
[![SBOM: SPDX + CycloneDX](https://img.shields.io/badge/SBOM-SPDX%20%2B%20CycloneDX-0A7BBB?logo=spdx&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/releases/latest)
[![Base OS](https://img.shields.io/badge/base-Debian%2013%20(trixie--slim)-A81D33?logo=debian&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/blob/main/Dockerfile)
[![Architectures](https://img.shields.io/badge/arch-amd64%20%7C%20arm64-007ec6?logo=linux&logoColor=white)](https://github.com/dgcosenza/filezilla-docker#supported-architectures)
[![Healthcheck: CI Verified](https://img.shields.io/badge/healthcheck-CI%20verified-brightgreen?logo=docker&logoColor=white)](https://github.com/dgcosenza/filezilla-docker#healthcheck)
[![Renovate Enabled](https://img.shields.io/badge/renovate-enabled-1A1F6C?logo=renovate&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/blob/main/renovate.json)
[![Dependabot Enabled](https://img.shields.io/badge/dependabot-enabled-025E8C?logo=dependabot&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/blob/main/.github/dependabot.yml)
[![Daily Rebuilds](https://img.shields.io/badge/rebuilds-daily-2088FF?logo=githubactions&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/actions/workflows/daily.yml)

[![Latest Release](https://img.shields.io/github/v/release/dgcosenza/filezilla-docker?label=version&logo=github)](https://github.com/dgcosenza/filezilla-docker/releases/latest)
[![Release Date](https://img.shields.io/github/release-date/dgcosenza/filezilla-docker?label=released&logo=github)](https://github.com/dgcosenza/filezilla-docker/releases/latest)
[![Last Commit](https://img.shields.io/github/last-commit/dgcosenza/filezilla-docker?logo=github)](https://github.com/dgcosenza/filezilla-docker/commits/main)
[![Docker Pulls](https://img.shields.io/docker/pulls/dgcosenza/filezilla?logo=docker&logoColor=white)](https://hub.docker.com/r/dgcosenza/filezilla)
[![Docker Image Size](https://img.shields.io/docker/image-size/dgcosenza/filezilla/latest?logo=docker&logoColor=white)](https://hub.docker.com/r/dgcosenza/filezilla)
[![Registries: Docker Hub + GHCR + GitLab](https://img.shields.io/badge/registries-Docker%20Hub%20%2B%20GHCR%20%2B%20GitLab-2496ED?logo=docker&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/pkgs/container/filezilla)
[![Packaging License: MIT](https://img.shields.io/badge/packaging-MIT-blue?logo=opensourceinitiative&logoColor=white)](https://github.com/dgcosenza/filezilla-docker/blob/main/LICENSE)
[![Upstream License](https://img.shields.io/badge/upstream-GPL--2.0--or--later-green?logo=opensourceinitiative&logoColor=white)](https://filezilla-project.org/)
[![GitHub Issues](https://img.shields.io/github/issues/dgcosenza/filezilla-docker?logo=github)](https://github.com/dgcosenza/filezilla-docker/issues)
[![FNX Labs Catalog](https://img.shields.io/badge/catalog-FNX%20Labs-0b1020?logo=githubpages&logoColor=white)](https://dgcosenza.github.io/)
[![Retention Policy](https://img.shields.io/endpoint?url=https%3A%2F%2Fdgcosenza.github.io%2Fbadges%2Fcatalog%2Fretention.json)](https://dgcosenza.github.io/#retention-policy)

> **What it is for (Cloud, Docs & Files):** Graphical FileZilla FTP, FTPS, and SFTP file transfer client running in a container and accessible from any web browser over noVNC.

A hardened multi-arch **FileZilla** browser-accessible Web Desktop container built on **Debian 13 (`trixie-slim`)** with TigerVNC, Openbox, SHA-256-verified static noVNC `1.7.0`, and NGINX HTTP/HTTPS reverse proxy. Maintained by **Daniel G. Cosenza from FNX Labs**.

- **Docker Hub:** [`dgcosenza/filezilla`](https://hub.docker.com/r/dgcosenza/filezilla)
- **GitHub Container Registry (GHCR):** [`ghcr.io/dgcosenza/filezilla`](https://github.com/dgcosenza/filezilla-docker/pkgs/container/filezilla) (identical signed multi-arch digest)
- **GitLab Container Registry:** [`registry.gitlab.com/dgcosenza/containers/filezilla`](https://gitlab.com/dgcosenza/containers/container_registry/13089870) (identical signed digest)
- **Source Repository:** [`dgcosenza/filezilla-docker`](https://github.com/dgcosenza/filezilla-docker)

## Overview

`dgcosenza/filezilla` packages **FileZilla** (`3.68.1`) on **Debian 13 (`trixie-slim`)** inside a hardened browser-accessible TigerVNC + Openbox + noVNC `1.7.0` + NGINX (`:3000` HTTP / `:3001` HTTPS) desktop with `/config` and `/storage` volumes.

## Current Versions

<!-- versions:start -->
| Component | Resolved Version |
| --- | --- |
| FileZilla | `3.68.1` |
| Base OS | `Debian 13.8 (trixie-slim)` |
| Architectures | `linux/amd64, linux/arm64` |
| Uncompressed size (per arch) | `amd64: 249.2 MB, arm64: 702.7 MB` |
| Last verified build (UTC) | `2027-01-02` |
| Published multi-arch digest | `dgcosenza/filezilla@sha256:0687acee7971dbb71de39dc06458cfc52dd2dcc9ce1c80155d6d456997b2323c` |
| GHCR mirror | `ghcr.io/dgcosenza/filezilla@sha256:0687acee7971dbb71de39dc06458cfc52dd2dcc9ce1c80155d6d456997b2323c` |
| GitLab mirror | `registry.gitlab.com/dgcosenza/containers/filezilla@sha256:0687acee7971dbb71de39dc06458cfc52dd2dcc9ce1c80155d6d456997b2323c` |
| Supply chain | Cosign OIDC signed + SPDX & CycloneDX SBOM attestations + SLSA Build L3 provenance |
| Security gate (Trivy + Grype on SBOM) | **0 fixable findings of any severity** (54 upstream-unfixed) |
<!-- versions:end -->

## Supported Tags

Identical signed multi-arch digests are published to **Docker Hub** (`dgcosenza/filezilla`), **GHCR** (`ghcr.io/dgcosenza/filezilla`), and **GitLab Container Registry** (`registry.gitlab.com/dgcosenza/containers/filezilla`).

| Tag | Policy | Description |
| --- | --- | --- |
| `latest` | Moving | Latest verified multi-arch build passing all CVE, Dive, and smoke gates. |
| `<version>` (e.g. `3.68.1`) | Moving | Latest verified build for that upstream release. |
| `<version>-<YYYYMMDD>` | **Immutable** | Date-stamped daily security rebuild. |
| `sha-<short>` | **Immutable** | Git commit tag from this repository. |

Pin production deployments by immutable digest: `dgcosenza/filezilla@sha256:<digest>` or `ghcr.io/dgcosenza/filezilla@sha256:<digest>`.

**Retention policy:** Floating/series tags (`latest`, version series) and GitHub Releases are kept indefinitely; current + 2 prior upstream versions are protected; daily `*-YYYYMMDD` snapshots are retained for **30 days** (min 14) and `sha-*` tags for **14 days** (min 7), pruned weekly on Sundays - see the [FNX Labs Retention & Cleanup Policy](https://dgcosenza.github.io/#retention-policy).
## Supported Architectures

| Architecture | Status | Verification |
| --- | --- | --- |
| `linux/amd64` | **Published & natively tested** | Native x86_64 build, smoke test, Dive >= 95%, Trivy + Grype 0 fixable CVEs, Cosign OIDC, SLSA L3. |
| `linux/arm64` | **Published & natively tested** | Native ARM64 build, smoke test, Dive >= 95%, Trivy + Grype 0 fixable CVEs, Cosign OIDC, SLSA L3. |

## Quick Start

> **Volume ownership note:** `docker-compose.example.yml` defaults to a named Docker volume so non-root runtime permissions (`1000:1000`) are initialized automatically; if switching to a host bind mount, pre-create the directory owned by `1000:1000` before `docker compose up -d`.

```bash
docker run -d --name filezilla --restart unless-stopped \
  --security-opt no-new-privileges:true --shm-size 1g \
  -p 127.0.0.1:3000:3000 -p 127.0.0.1:3001:3001 \
  -e PUID=1000 -e PGID=1000 -e TZ=Etc/UTC \
  -v filezilla_config:/config \
  dgcosenza/filezilla:latest
```

## Compose Example

See [`docker-compose.example.yml`](https://github.com/dgcosenza/filezilla-docker/blob/main/docker-compose.example.yml):

```yaml
services:
  filezilla:
    image: dgcosenza/filezilla:latest
    container_name: filezilla
    restart: unless-stopped
    shm_size: "1gb"
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:3000:3000"
      - "127.0.0.1:3001:3001"
    environment:
      PUID: "1000"
      PGID: "1000"
      TZ: "Etc/UTC"
      TITLE: "FileZilla"
      CUSTOM_USER: "admin"
      PASSWORD_FILE: "/run/secrets/filezilla_password"
    secrets:
      - filezilla_password
    volumes:
      - filezilla_config:/config
      - filezilla_storage:/storage
secrets:
  filezilla_password:
    file: ./secrets/filezilla_password.txt
volumes:
  filezilla_config:
  filezilla_storage:
```

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `PUID` / `PGID` | `1000` / `1000` | UID and GID mapped to the desktop user `abc`. |
| `CUSTOM_USER` | `abc` | Username when HTTP Basic Authentication is enabled. |
| `PASSWORD` / `PASSWORD_FILE` | *(empty)* | Optional password or Docker secret path enabling HTTP Basic Auth on `:3000` / `:3001`. |
| `SCREEN_WIDTH` / `SCREEN_HEIGHT` | `1440` / `900` | Initial virtual display geometry (`AcceptSetDesktopSize=1` resizes dynamically). |
| `TITLE` | `FileZilla` | Browser tab title in the noVNC web client. |
| `TZ` | `Etc/UTC` | Container timezone. |

**Ports:** `3000/tcp` (HTTP noVNC), `3001/tcp` (HTTPS noVNC). **Volumes:** `/config`, `/storage`. **User:** `abc` (`PUID:PGID`, default `1000:1000` via `setpriv`). **PID 1:** `tini`.

## Healthcheck

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD ["sh", "-c", "curl -sk -o /dev/null -w '%{http_code}' --max-time 5 https://127.0.0.1:3001/ | grep -qE '^(200|301|302|401)$'"]
```

Probes `https://127.0.0.1:3001/` and verifies TLS + NGINX + noVNC readiness (`200` or `401` when Basic Auth is active).

## Web Desktop Architecture & Authentication

1. Connect over HTTPS at `https://127.0.0.1:3001/` (or place behind a TLS reverse proxy on `:3000`).
2. Provide `PASSWORD_FILE=/run/secrets/...` to enforce bcrypt HTTP Basic Authentication via NGINX.

## Supply-Chain Verification

```bash
cosign verify \
  --certificate-identity-regexp="^https://github\.com/dgcosenza/filezilla-docker/\.github/workflows/daily\.yml@refs/heads/main$" \
  --certificate-oidc-issuer="https://token.actions.githubusercontent.com" \
  ghcr.io/dgcosenza/filezilla:latest

# Identical signed digests are also verifiable on Docker Hub (dgcosenza/filezilla:latest) and GitLab (registry.gitlab.com/dgcosenza/containers/filezilla:latest)

gh attestation verify oci://ghcr.io/dgcosenza/filezilla:latest --owner dgcosenza
```

## Security

- **0 fixable vulnerabilities of any severity:** Hard-gated in CI by **Trivy** (`UNKNOWN`–`CRITICAL`, `--ignore-unfixed`, exit 1) and **Grype** on the Syft SPDX SBOM (`--only-fixed --fail-on negligible`) on both `amd64` and `arm64`.
- **Hardened runtime:** Runs under `tini` PID 1 with least-privilege capabilities and `no-new-privileges:true`.
- Report issues via [`SECURITY.md`](https://github.com/dgcosenza/filezilla-docker/blob/main/SECURITY.md).

## Build Locally

```bash
docker buildx build --platform linux/amd64 --load -t dgcosenza/filezilla:local .
./tests/smoke.sh dgcosenza/filezilla:local
```

## Update Policy

[`.github/workflows/daily.yml`](https://github.com/dgcosenza/filezilla-docker/blob/main/.github/workflows/daily.yml) runs daily at **05:53 UTC** with `--no-cache`: refreshes the `debian:13.8-slim` digest and OS security patches, runs smoke + Dive + Trivy + Grype gates on `amd64` and `arm64`, publishes identical Cosign-signed SLSA L3 digests to Docker Hub, GHCR, and GitLab Container Registry, creates a signed GitHub Release, syncs docs & Docker Hub overview, and manages a single `ci-failure` issue.

## Design Decisions

- **Browser-accessible FTP/FTPS/SFTP client:** Provides FileZilla over HTTPS `:3001` with optional HTTP Basic Auth.
- **Non-root execution:** Runs as `abc` (`1000:1000`) via `setpriv`.

## License

Packaging, scripts, workflows, and documentation (`packaging: MIT`, `upstream: GPL-2.0-or-later`) are licensed under the [MIT License](https://github.com/dgcosenza/filezilla-docker/blob/main/LICENSE) - copyright **Daniel G. Cosenza from FNX Labs**. Third-party upstream notices: [`THIRD-PARTY-NOTICES.md`](https://github.com/dgcosenza/filezilla-docker/blob/main/THIRD-PARTY-NOTICES.md).

## Credits

Maintained by **Daniel G. Cosenza from FNX Labs**. Upstream project: [filezilla-project/filezilla](https://filezilla-project.org/).
