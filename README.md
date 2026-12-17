# tinygo

[中文版本](./README.cn.md)

Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.

[![x-cmd/install — tinygo Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/tinygo.svg)](https://x-cmd.com/install/tinygo)

## Install

```sh
x install tinygo
```

## Code insight

Total: **221,132** lines of code across **2591** files in the top 5 languages.

| Language | Code | Comments | Blanks | Files |
|----------|-----:|---------:|-------:|------:|
| Go | 193,716 | 40,802 | 30,401 | 1952 |
| LLVM | 13,202 | 803 | 2,558 | 118 |
| Json | 4,433 | 0 | 5 | 409 |
| AssemblyGAS | 3,698 | 1,421 | 689 | 83 |
| C | 1,895 | 315 | 355 | 29 |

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

- **Latest**: `v0.45.0` (2026-12-01)
- **Last commit**: 2026-12-17
- **Assets in release**: 9

## Popularity

- **Stars**: 18,245 · **Forks**: 1,159 · **Open issues**: 2,149 · **Contributors**: 294

## Totals (cumulative)

- **Releases**: 55 · **Merged PRs**: 3954 · **Open PRs**: 146 · **Closed issues**: 1749 · **Open issues**: 400 · **Commits**: 6077

## Recent activity

| Window | Since | Releases | Merged PRs | Open PRs | Closed issues | Open issues | Commits |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-11-17 | 1 | 521 | 87 | 71 | 70 | 567 |
| last60d | 2026-10-18 | 2 | 808 | 106 | 110 | 126 | 909 |
| 90d | 2026-09-18 | 3 | 940 | 111 | 143 | 151 | 1121 |
| last180d | 2026-06-20 | 4 | 1070 | 120 | 185 | 165 | 1371 |
| 360d | 2025-12-22 | 6 | 1264 | 125 | 244 | 182 | 1636 |
| last720d | 2024-12-27 | 12 | 1488 | 131 | 350 | 223 | 1965 |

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

## Distribution status

Reported by **25** distros on [repology.org](https://repology.org/project/tinygo). **4** are ✅ on the latest upstream release, **20** are ⚠️ on an older version.

| Distro | Version | Status |
|--------|---------|--------|
| Arch | `0.43.0` | ⚠️ outdated |
| Fedora rawhide | `0.39.0` | ⚠️ outdated |
| Nix unstable | `0.45.0` | ✅ latest |
| openSUSE Tumbleweed | `0.43.0` | ⚠️ outdated |

## Improve this data

Install metadata for tinygo lives in the [x-cmd/install](https://github.com/x-cmd/install) index — a curated YAML package list that x-cmd consumes at install time. If `tinygo` is missing, out of date, or installs incorrectly, please open an issue or PR there:

- **Open an issue**: <https://github.com/x-cmd/install/issues/new>
- **Edit the package entry**: <https://github.com/x-cmd/install/edit/main/tinygo.yml> (or whichever path the index uses)

The data on this page (card / loc / scorecard / release) is auto-collected by [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) and is regenerated daily. Improvements to *install behaviour* (which version gets installed, platform-specific quirks, dependencies) belong upstream in the index.

_Snapshot: `data/card/261217.yml` · 2026-12-17T07:37:40Z._
