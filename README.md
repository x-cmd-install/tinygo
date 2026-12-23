# tinygo

[中文版本](./README.cn.md)

Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.

[![x-cmd/install — tinygo Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/tinygo.svg)](https://x-cmd.com/install/tinygo)

## Install

```sh
x install tinygo
```

## Code insight

Total: **231,428** lines of code across **2717** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 201,611 | 41,752 | 31,472 | 2052 |
| LLVM | 14,460 | 861 | 2,795 | 131 |
| Json | 4,597 | 0 | 5 | 420 |
| AssemblyGAS | 3,935 | 1,456 | 735 | 85 |
| C | 1,999 | 332 | 371 | 29 |

## OpenSSF Scorecard

Overall score: **5.8 / 10**

Lowest-scoring checks:

- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Security-Policy** (0/10) — security policy file not detected

## Source

- **Upstream**: <https://github.com/tinygo-org/tinygo>
- **Homepage**: <https://tinygo.org>
- **License**: NOASSERTION

## Release

- **Latest**: `dev-latest` (2026-12-01)
- **Last commit**: 2026-12-23
- **Assets in release**: 9

## Popularity

- **Stars**: 18,268 · **Forks**: 1,167 · **Open issues**: 2,193 · **Contributors**: 299

## Totals (cumulative)

- **Releases**: 56 · **Merged PRs**: 4109 · **Open PRs**: 140 · **Closed issues**: 1775 · **Open issues**: 418 · **Commits**: 6266

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-23 | 2 | 571 | 83 | 90 | 81 | 578 |
| last60d | 2026-10-24 | 3 | 904 | 105 | 120 | 125 | 1013 |
| 90d | 2026-09-24 | 4 | 1063 | 110 | 165 | 170 | 1251 |
| last180d | 2026-06-26 | 5 | 1218 | 116 | 208 | 185 | 1555 |
| 360d | 2025-12-28 | 7 | 1414 | 120 | 267 | 202 | 1819 |
| last720d | 2025-01-02 | 13 | 1642 | 125 | 373 | 242 | 2154 |

## Release assets

| Asset | Size | Target |
|-------|-----:|--------|
| [tinygo0.45.0.darwin-amd64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.darwin-amd64.tar.gz) | 160.4 MiB | `native/darwin/x64` |
| [tinygo0.45.0.darwin-arm64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.darwin-arm64.tar.gz) | 157.7 MiB | `native/darwin/arm64` |
| [tinygo0.45.0.linux-amd64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.linux-amd64.tar.gz) | 180.1 MiB | `native/linux/x64` |
| [tinygo0.45.0.linux-arm.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.linux-arm.tar.gz) | 172.1 MiB | `native/linux/arm` |
| [tinygo0.45.0.linux-arm64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.linux-arm64.tar.gz) | 175.0 MiB | `native/linux/arm64` |
| [tinygo0.45.0.windows-amd64.zip](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.windows-amd64.zip) | 172.6 MiB | `native/win/x64` |
| [tinygo_0.45.0_amd64.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo_0.45.0_amd64.deb) | 180.5 MiB | `runtime/deb/amd64` |
| [tinygo_0.45.0_arm64.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo_0.45.0_arm64.deb) | 172.8 MiB | `runtime/deb/arm64` |
| [tinygo_0.45.0_armhf.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo_0.45.0_armhf.deb) | 169.8 MiB | `runtime/deb/armhf` |

## Improve this data

Install metadata for tinygo lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `tinygo` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/tinygo.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261223.yml` · 2026-12-23T07:14:47Z._
