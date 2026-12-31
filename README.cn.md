# tinygo

[English version](./README.md)

Go compiler for small places. Microcontrollers, WebAssembly (WASM/WASI), and command-line tools. Based on LLVM.

[![x-cmd/install — tinygo Code Quality Monitoring Repo Card](https://x-cmd.com/repo-card/tinygo.svg?lang=zh)](https://x-cmd.com/install/tinygo)

## 安装

```sh
x install tinygo
```

## 代码洞察

合计: **237,395** 行代码（覆盖前 5 种语言、共 **2827** 个文件）。

| 语言 | 代码 | 注释 | 空行 | 文件数 |
|------|-----:|-----:|-----:|------:|
| Go | 206,085 | 42,424 | 32,256 | 2136 |
| LLVM | 15,164 | 914 | 2,948 | 144 |
| Json | 4,722 | 0 | 5 | 428 |
| AssemblyGAS | 4,219 | 1,507 | 767 | 89 |
| C | 2,212 | 348 | 402 | 30 |

## OpenSSF Scorecard 评分

总评分: **5.8 / 10**

评分最低的几项:

- **Token-Permissions** (0/10) — detected GitHub workflow tokens with excessive permissions
- **CII-Best-Practices** (0/10) — no effort to earn an OpenSSF best practices badge detected
- **Security-Policy** (0/10) — security policy file not detected

## 源代码

- **上游仓库**: <https://github.com/tinygo-org/tinygo>
- **官网**: <https://tinygo.org>
- **许可证**: NOASSERTION

## 发布

- **最新版本**: `dev-latest` (2026-12-01)
- **最近提交**: 2026-12-31
- **Release 含资产**: 9 个

## 流行度

- **Star**: 18,292 · **Fork**: 1,183 · **开放 issue**: 2,242 · **贡献者**: 307

## 累计统计

- **发布数**: 56 · **已合并 PR**: 4303 · **开放 PR**: 133 · **已关闭 issue**: 1861 · **开放 issue**: 381 · **提交数**: 6482

## 最近活动

| 时间窗口 | 起始 | 发布 | 已合并 PR | 开放 PR | 已关闭 issue | 开放 issue | 提交 |
|---|---|---:|---:|---:|---:|---:|---:|
| 30d | 2026-12-01 | 2 | 603 | 80 | 94 | 78 | 645 |
| last60d | 2026-11-01 | 2 | 1027 | 103 | 157 | 116 | 1165 |
| 90d | 2026-10-02 | 4 | 1212 | 109 | 200 | 164 | 1409 |
| last180d | 2026-07-04 | 5 | 1400 | 117 | 254 | 185 | 1751 |
| 360d | 2026-01-05 | 7 | 1604 | 121 | 315 | 197 | 2028 |
| last720d | 2025-01-10 | 13 | 1831 | 124 | 421 | 236 | 2366 |

## Release 资产

| 资产 | 大小 | 目标平台 |
|------|-----:|----------|
| [tinygo0.45.0.darwin-amd64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.darwin-amd64.tar.gz) | 160.4 MiB | `native/darwin/x64` |
| [tinygo0.45.0.darwin-arm64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.darwin-arm64.tar.gz) | 157.7 MiB | `native/darwin/arm64` |
| [tinygo0.45.0.linux-amd64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.linux-amd64.tar.gz) | 180.1 MiB | `native/linux/x64` |
| [tinygo0.45.0.linux-arm.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.linux-arm.tar.gz) | 172.1 MiB | `native/linux/arm` |
| [tinygo0.45.0.linux-arm64.tar.gz](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.linux-arm64.tar.gz) | 175.0 MiB | `native/linux/arm64` |
| [tinygo0.45.0.windows-amd64.zip](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo0.45.0.windows-amd64.zip) | 172.6 MiB | `native/win/x64` |
| [tinygo_0.45.0_amd64.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo_0.45.0_amd64.deb) | 180.5 MiB | `runtime/deb/amd64` |
| [tinygo_0.45.0_arm64.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo_0.45.0_arm64.deb) | 172.8 MiB | `runtime/deb/arm64` |
| [tinygo_0.45.0_armhf.deb](https://github.com/tinygo-org/tinygo/releases/download/v0.45.0/tinygo_0.45.0_armhf.deb) | 169.8 MiB | `runtime/deb/armhf` |

## 改进这些数据

tinygo 的安装元数据由 [x-cmd/install](https://github.com/x-cmd/install) 索引维护——这是一份由 x-cmd 在安装时读取的精选 YAML 包列表。如果 `tinygo` 缺失、过期，或安装行为有问题，欢迎在该 repo 提 issue 或 PR：

- **提交 issue**: <https://github.com/x-cmd/install/issues/new>
- **编辑包条目**: <https://github.com/x-cmd/install/edit/main/tinygo.yml>（或索引实际使用的路径）

本页面的数据（card / loc / scorecard / release）由 [x-cmd-install-action](https://github.com/x-cmd-install/x-cmd-install-action) 自动采集，每日重新生成。**安装行为**（版本选择、平台差异、依赖处理）的改进应提交到上游索引。

_数据快照: `data/card/261231.yml` · 2026-12-31T07:34:55Z._
