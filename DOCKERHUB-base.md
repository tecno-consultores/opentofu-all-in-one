# sinfallas/base-opentofu

[![Docker Pulls](https://img.shields.io/docker/pulls/sinfallas/base-opentofu?style=flat&logo=docker&color=0db7ed)](https://hub.docker.com/r/sinfallas/base-opentofu)
[![Multi-Arch](https://img.shields.io/badge/Arch-linux%2Famd64%20%7C%20linux%2Farm64-informational)](https://hub.docker.com/r/sinfallas/base-opentofu)
[![Non-Root](https://img.shields.io/badge/User-10001%3A10001%20non--root-brightgreen)](https://hub.docker.com/r/sinfallas/base-opentofu)
[![License: GPL-2.0-only](https://img.shields.io/badge/License-GPL--2.0--only-blue.svg)](https://github.com/tecno-consultores/opentofu-all-in-one/blob/main/LICENSE)
[![Docs](https://img.shields.io/badge/Docs-EN%20%7C%20ES-0db7ed)](https://docs-11x.tecnoconsultores.net/qa-11x/docker-images/)

A minimal, non-root, multi-architecture **OpenTofu IaC verification** container image (`debian:trixie-slim`) preloaded with **`tofu`** (OpenTofu), **`tflint`**, and OPA/Rego **`conftest`** — built from commit-pinned Go 1.27 sources with zero cloud credentials, zero background daemons, and zero host installs.

**Works 100% standalone** in any OpenTofu repository or CI/CD pipeline (`fmt`, `validate`, `test`, `tflint`, `conftest`). It is also used as an official IaC verification image by the [QA-11X](https://docs-11x.tecnoconsultores.net/qa-11x/) ecosystem, though **no QA-11X setup is required**.

> Need the full operational environment with SemaphoreUI, AWS CLI, Google Cloud CLI, and Ansible? Use [`sinfallas/opentofu-all-in-one`](https://hub.docker.com/r/sinfallas/opentofu-all-in-one).
> Using HashiCorp Terraform instead? Use [`sinfallas/base-terraform`](https://hub.docker.com/r/sinfallas/base-terraform).

---

## Quick Start (Standalone Usage)

### 1. Format, validate, lint, and test your OpenTofu repository

```bash
docker run --rm \
  -u "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -v "$(pwd):/workspace" \
  -w /workspace \
  sinfallas/base-opentofu:latest \
  bash -euo pipefail -c "tofu fmt -check -recursive && tofu init -backend=false -input=false && tofu validate && tflint --recursive"
```

### 2. Optional: Air-gapped offline validation + OPA/Rego policy checks (`--network none`)

```bash
docker run --rm --restart=no --network none --read-only \
  --cap-drop=ALL --security-opt=no-new-privileges:true \
  --tmpfs /tmp:rw,noexec,nosuid,nodev \
  -u "$(id -u):$(id -g)" \
  -e HOME=/tmp \
  -e TF_PLUGIN_CACHE_DIR=/tofu/plugin-cache \
  -v "$(pwd):/workspace" \
  -v "${HOME}/.cache/tofu-plugins:/tofu/plugin-cache:ro" \
  -w /workspace \
  sinfallas/base-opentofu:latest \
  bash -euo pipefail -c "tofu fmt -check -recursive && tofu validate && tofu test && conftest test --policy policy ."
```

---

## Supported Tags & Architectures

| Tag | OpenTofu / Base OS | Architectures | Channel |
| :--- | :--- | :--- | :--- |
| `latest`, `stable`, `1.13` | OpenTofu `1.13.13` (`debian:trixie-slim`) | `linux/amd64`, `linux/arm64` | Current default |

---

## What's Included

- **IaC & Policy Binaries (Go 1.27 source builds):** `tofu` (OpenTofu `1.13.13`, `MPL-2.0`), `tflint` `0.66.0` (`MPL-2.0`), `conftest` `0.71.1` (`Apache-2.0`).
- **Minimal Runtime:** `bash`, `ca-certificates`, `git`, `jq`, `tzdata`.
- **Container Defaults:** `USER 10001:10001` (`appuser`), `WORKDIR /workspace`, `HOME=/tmp`, `TF_IN_AUTOMATION=1`, `CHECKPOINT_DISABLE=1`, `OPENTOFU_TELEMETRY_OPT_OUT=1`, `TFLINT_PLUGIN_DIR=/tflint/plugins`, `CMD ["/bin/bash"]`.

---

## Documentation, Source & Support

- **Full Standalone Guide & CI/CD Recipes:** [English](https://docs-11x.tecnoconsultores.net/qa-11x/docker-images/) · [Español](https://docs-11x.tecnoconsultores.net/es/qa-11x/docker-images/)
- **Docker Troubleshooting (UID/GID, caches & read-only tips):** [docs-11x.tecnoconsultores.net/qa-11x/docker-troubleshooting/](https://docs-11x.tecnoconsultores.net/qa-11x/docker-troubleshooting/)
- **Source Code & `Dockerfile-base`:** [github.com/tecno-consultores/opentofu-all-in-one](https://github.com/tecno-consultores/opentofu-all-in-one)
- **License:** [GPL-2.0-only](https://github.com/tecno-consultores/opentofu-all-in-one/blob/main/LICENSE) — Copyright (C) 2026 Jesus Palencia (Tecno Consultores)
