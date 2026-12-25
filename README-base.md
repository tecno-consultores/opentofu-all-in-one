# sinfallas/base-opentofu

[![Docker Pulls base-opentofu](https://img.shields.io/docker/pulls/sinfallas/base-opentofu?style=flat&logo=docker&label=pulls&color=0db7ed)](https://hub.docker.com/r/sinfallas/base-opentofu)
[![Multi-Arch base-opentofu](https://img.shields.io/badge/arch-linux%2Famd64%20%7C%20linux%2Farm64-informational)](https://hub.docker.com/r/sinfallas/base-opentofu)
[![Non-Root 10001](https://img.shields.io/badge/user-10001%3A10001%20non--root-brightgreen)](https://github.com/tecno-consultores/opentofu-all-in-one/blob/main/Dockerfile-base)
[![QA-11X Rule Zero](https://img.shields.io/badge/QA--11X-Offline--Ready%20%7C%20Read--Only-0db7ed)](https://github.com/tecno-consultores/qa-11x)
[![License: GPL-2.0-only](https://img.shields.io/badge/License-GPL--2.0--only-blue.svg)](https://github.com/tecno-consultores/opentofu-all-in-one/blob/main/LICENSE)

## Overview

`sinfallas/base-opentofu` is a hardened, minimal, non-root (`10001:10001`), multi-architecture (`linux/amd64`, `linux/arm64`) **OpenTofu QA-11X Rule Zero** runner built on `debian:trixie-slim`.

It is designed for reproducible, air-gapped (`--network none --read-only --cap-drop=ALL`) IaC verification: `tofu fmt`, `tofu validate`, `tofu test` (offline mock providers), `tflint`, and OPA/Rego `conftest` policy enforcement.

> Need the full operational environment with SemaphoreUI, AWS CLI, Google Cloud CLI, and Ansible? Use [`sinfallas/opentofu-all-in-one`](https://hub.docker.com/r/sinfallas/opentofu-all-in-one).

## Supported Tags and Architectures

| Tag | OpenTofu Version | Base OS | Architectures |
| :--- | :--- | :--- | :--- |
| `latest`, `stable`, `1.13` | `1.13.13` | `debian:trixie-slim` | `linux/amd64`, `linux/arm64` |

## Preinstalled Toolchain (Commit-Pinned Go 1.27 Source Builds, 0 HIGH/CRITICAL CVEs)

* **OpenTofu `1.13.13` (`tofu`):** Built from official MPL-2.0 source pinned to commit `2128d3c7da4842278db50c96dc22df2ce578095b` on Go 1.27 with CVE-patched dependencies (`linux/amd64` & `linux/arm64`).
* **TFLint `0.66.0` (`tflint`):** Built from official MPL-2.0 source pinned to commit `682cb3563394ecef93f0974fc19588ba3a1afcdb`.
* **Conftest `0.71.1` (`conftest`):** Built from official Apache-2.0 source pinned to commit `8f7ac015cb51d81992f2ffbe2b0c1451fd05d1c5`.
* **Minimal Runtime:** `bash`, `ca-certificates`, `git`, `jq`, `tzdata`.

## Environment Variables, Permissions, and HEALTHCHECK

| Setting | Default Value | Purpose |
| :--- | :--- | :--- |
| `USER` | `10001:10001` (`appuser`) | Non-root runtime compatible with `-u "$(id -u):$(id -g)"` |
| `WORKDIR` | `/workspace` | Mount point for your IaC repository |
| `HOME` | `/tmp` | Writable home directory under `--read-only` rootfs |
| `TF_IN_AUTOMATION` | `1` | Deterministic non-interactive CI output |
| `CHECKPOINT_DISABLE` | `1` | Disables update/telemetry network checks |
| `OPENTOFU_TELEMETRY_OPT_OUT` | `1` | Explicitly opts out of telemetry |
| `TFLINT_PLUGIN_DIR` | `/tflint/plugins` | Mountable offline TFLint plugin cache |
| `HEALTHCHECK` | `tofu version && tflint --version && conftest --version` | Interval `30s`, timeout `10s`, retries `3` |

## Quickstart (Air-Gapped Read-Only QA)

```bash
docker run --rm --restart=no --network none --read-only \
  --cap-drop=ALL --security-opt=no-new-privileges:true \
  --tmpfs /tmp:rw,noexec,nosuid,nodev \
  -u "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -e TF_PLUGIN_CACHE_DIR=/tofu/plugin-cache \
  -v "$(pwd):/workspace" \
  -v "${HOME}/.cache/qa-11x-tofu:/tofu/plugin-cache" \
  -w /workspace \
  sinfallas/base-opentofu:latest \
  bash -euo pipefail -c "
    tofu fmt -check -recursive
    tofu init -backend=false -input=false
    tofu validate
    tofu test
    tflint --recursive
    conftest test --policy policy .
  "
```

## Build & Local Certification

```bash
./build-base.sh --check
./build-base.sh --local
./build-base.sh --arm64-check
```

## Source Code, Author, and License

* **GitHub Repository:** [tecno-consultores/opentofu-all-in-one](https://github.com/tecno-consultores/opentofu-all-in-one)
* **License:** GPL-2.0-only — Copyright (C) 2026 Jesus Palencia (Creado en Tecno Consultores)
