# tinygo

[中文版本](./README.cn.md)

Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.

[![x-cmd/install — tinygo Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/tinygo.svg)](https://x-cmd.com/install/tinygo)

## Install

```sh
x install tinygo
```

## Code insight

Total: **229,203** lines of code across **2697** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 199,583 | 41,581 | 31,276 | 2035 |
| LLVM | 14,278 | 856 | 2,758 | 128 |
| Json | 4,595 | 0 | 5 | 420 |
| AssemblyGAS | 3,935 | 1,456 | 735 | 85 |
| C | 2,005 | 332 | 373 | 29 |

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
- **Last commit**: 2026-12-22
- **Assets in release**: 9

## Popularity

- **Stars**: 18,262 · **Forks**: 1,165 · **Open issues**: 2,187 · **Contributors**: 297

## Totals (cumulative)

- **Releases**: 56 · **Merged PRs**: 4080 · **Open PRs**: 138 · **Closed issues**: 1767 · **Open issues**: 420 · **Commits**: 6235

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-22 | 2 | 563 | 82 | 85 | 86 | 547 |
| last60d | 2026-10-23 | 3 | 887 | 103 | 115 | 129 | 982 |
| 90d | 2026-09-23 | 4 | 1041 | 108 | 159 | 172 | 1220 |
| last180d | 2026-06-25 | 5 | 1190 | 114 | 202 | 186 | 1524 |
| 360d | 2025-12-27 | 7 | 1388 | 118 | 260 | 203 | 1788 |
| last720d | 2025-01-01 | 13 | 1613 | 123 | 367 | 243 | 2123 |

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

_Snapshot: `data/card/261222.yml` · 2026-12-22T07:09:29Z._
