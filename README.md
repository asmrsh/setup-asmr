# `asmrsh/setup-asmr`

> **Official GitHub Action for setting up [`asmr`](https://github.com/asmrsh/asmr) and [`asff`](https://github.com/asmrsh/asff) in CI.**

Install the self-hosted, zero-libc x86_64 assembly package manager (`asmr` + `asmrx`) and static safety checker/formatter (`asff`) in seconds on `ubuntu-latest` runners.

## Quick Start

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: asmrsh/setup-asmr@v1
        with:
          sync: true
      - run: asff check
      - run: asff format --check
```

## Inputs

| Input | Default | Description |
| --- | --- | --- |
| `version` | `latest` | `asmr` release tag to install (e.g. `v0.3.1` or `latest`) |
| `install-asff` | `true` | Automatically install `asff` via `asmr install asff` |
| `sync` | `false` | Run `asmr sync` automatically if `asmr.toml` exists |
| `install-dir` | `~/.local/bin` | Custom installation directory |

## Outputs

| Output | Description |
| --- | --- |
| `asmr-version` | Installed `asmr --version` string |
| `asmr-path` | Absolute path to the installed `asmr` binary |

## Example: Building & Testing an `asmr` Binary

```yaml
- uses: actions/checkout@v4
- uses: asmrsh/setup-asmr@v1
  with:
    sync: true
- run: asmr build
- run: asff check && asff format --check
```

## License

MIT

## Documentation

[Project documentation](https://asmrsh.github.io/setup-asmr/) is generated from this repository.
