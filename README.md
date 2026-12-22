<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nikrun.dev/brand/nikrun-lockup-dark.svg">
    <img alt="Nikrun" src="https://nikrun.dev/brand/nikrun-lockup-light.svg" height="52">
  </picture>
</p>

# Nikrun GitHub Action

[![Test Action](https://github.com/nikrun/github-setup/actions/workflows/test.yml/badge.svg)](https://github.com/nikrun/github-setup/actions/workflows/test.yml)
[![License: GPL-3.0-or-later](https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg)](./LICENSE)
[![Website: nikrun.dev](https://img.shields.io/badge/website-nikrun.dev-0b0e14)](https://nikrun.dev)

> **Official GitHub Action (`nikrun/github-setup`) to install the standalone `nik` CLI for Free Pascal & Object Pascal in GitHub Actions workflows.**

[nikrun.dev](https://nikrun.dev) · [CLI](https://github.com/nikrun/cli) · [SDKs](https://github.com/nikrun/sdk) · [VS Code Extension](https://github.com/nikrun/vscode) · **[GitHub Action](https://github.com/nikrun/github-setup)** · [Website](https://github.com/nikrun/web) · [Examples](https://github.com/nikrun/examples)

---

**Nikrun GitHub Action** (`nikrun/github-setup`) installs the standalone **`nik` CLI** ([`nikrun/cli`](https://github.com/nikrun/cli)) into user scope (`~/.nikrun`) across Linux, macOS, and Windows (`x86_64` & `aarch64`) and adds `~/.nikrun/bin` to `GITHUB_PATH`.

The action invokes the official SHA-256-verified installer endpoints (`https://nikrun.dev/install.sh` and `https://nikrun.dev/install.ps1`) and leaves Free Pascal SDK and package provisioning directly to `nik` (for example on `nik build` or `nik test`).

---

## Quick Start

```yaml
name: Build

on: [push, pull_request]

jobs:
  build:
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    runs-on: ${{ matrix.os }}

    steps:
      - uses: actions/checkout@v7
      - uses: nikrun/github-setup@v1
      - run: nik test --locked
      - run: nik build -p release --locked
```

For `actions/cache` recipes (`~/.nikrun/sdk` and `~/.nikrun/cache/pkg`), single-runner cross-compilation matrices, LCOV test coverage export, and supported runner architectures, see **[CI/CD Documentation (`nikrun.dev/docs/ci`)](https://nikrun.dev/docs/ci)**.

---

## Inputs & Outputs

### Inputs

| Input | Default | Description |
| :--- | :--- | :--- |
| `channel` | `stable` | Release channel to install (`stable` or `insider`). |
| `version` | `""` | Specific `nik` CLI version or release tag (e.g. `0.17.0` or `v0.17.0-...`). When omitted, installs the latest release in `channel`. |
| `nikrun-home` | `""` | Custom `NIKRUN_HOME` directory (defaults to `~/.nikrun`). When provided, `NIKRUN_HOME` is also exported to `GITHUB_ENV` for subsequent steps. |

### Outputs

| Output | Description |
| :--- | :--- |
| `version` | Resolved `nik` CLI version tag reported by `nik self version`. |
| `nik-path` | Absolute path to the installed `nik` (`nik.exe` on Windows) binary. |
| `nikrun-home` | Resolved `NIKRUN_HOME` root directory. |

---

## License

Copyright (c) 2026 The Nikrun Contributors.

Licensed under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`) — see [LICENSE](./LICENSE).
