# Changelog

All notable changes to `sinfallas/opentofu-all-in-one` and `sinfallas/base-opentofu` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-31

### Added
- Added hardened non-root (`10001:10001`), multi-architecture (`linux/amd64`, `linux/arm64`) `Dockerfile-base` for `sinfallas/base-opentofu` (`:1.13`, `:stable`, `:latest`) built on `debian:trixie-slim` with commit-pinned Go `1.27` builds of OpenTofu `1.13.13`, `tflint` `0.66.0`, and OPA/Rego `conftest` `0.71.1`.
- Added `build-base.sh`, unified `build.sh` orchestrator, `docker-bake.hcl`, offline `example-base/` validation suite (fmt, validate, test, tflint, conftest), and Trivy `0.76.2` (`HIGH,CRITICAL = 0`) gate.
- Added standalone Docker Hub overviews (`DOCKERHUB.md`, `DOCKERHUB-base.md`) and dedicated `README-base.md`.
- Migrated legacy `changelog` to Keep a Changelog format (`CHANGELOG.md`).

### Security
- Pruned unused Canonical `/usr/bin/pebble` binary (`/usr/bin/pebble`, `/var/lib/pebble`) embedded in `ubuntu:26.04` from `Dockerfile` (`sinfallas/opentofu-all-in-one`) and rebuilt with updated Ubuntu `26.04` security packages.

## [2026-09-20]

### Changed
- Refreshed `sinfallas/opentofu-all-in-one` dependencies, `README.md`, and `docker-compose.yml`.

## [2026-08-18]

### Added
- Initial release of `sinfallas/opentofu-all-in-one` combining OpenTofu, AWS CLI v2, Google Cloud CLI, Ansible, and SemaphoreUI (`config.json`, `entrypoint.sh`, `configuraraws`, `docker-compose.yml`).
