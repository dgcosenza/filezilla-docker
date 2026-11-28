# Changelog

All notable changes to this image are documented in this file.
Maintainer: **Daniel G. Cosenza from FNX Labs**.

<!-- changelog:auto -->

## [3.68.1] — 2026-11-28

### Automated Daily Build
- Verified components: FileZilla `3.68.1`, Base OS `Debian 13.8 (trixie-slim)`.
- Architectures verified: `linux/amd64, linux/arm64` (native smoke tests + Dive efficiency gate).
- Upstream status: no new upstream release since previous build; refreshed base OS and dependencies.
- Vulnerability gate: **0 fixable findings of any severity** in Trivy and Grype (SBOM scan) (47 upstream-unfixed).
- Published multi-arch digest (Docker Hub + GHCR): `dgcosenza/filezilla@sha256:c6eb10121145b0da2527940241c0067b43865c8ffee01dad488f738c25636c8f` (Cosign OIDC signed + SPDX/CycloneDX SBOM + SLSA L3 provenance).

---

## [3.68.1] — 2026-11-28

### Added
- Initial hardened multi-arch (`linux/amd64`, `linux/arm64`) Debian 13 (`trixie-slim`) FileZilla `3.68.1` web desktop image with TigerVNC, Openbox, static noVNC `1.7.0`, NGINX HTTP/HTTPS proxy, live `HEALTHCHECK`, Cosign OIDC signing, SPDX/CycloneDX SBOMs, and SLSA Build L3 provenance.
