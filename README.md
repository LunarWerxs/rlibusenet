<div align="center">

<img src="assets/icon.svg" width="112" alt="rlibusenet icon">

# rlibusenet

### Native Rust Usenet library powering [rbittorrent](https://github.com/LunarWerxs/rbittorrent).

Hand it an `.nzb` and get verified, unpacked files: NNTP over TLS, yEnc, PAR2 repair, and archive extraction in one pure Rust pipeline.

[![Built with Rust](https://img.shields.io/badge/Rust-DEA584?logo=rust&logoColor=222)](https://rbt.lunarwerx.com/)
[![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D6)](https://rbt.lunarwerx.com/)
[![License](https://img.shields.io/badge/license-Proprietary-blue)](#licensing)
[![Stars](https://img.shields.io/github/stars/LunarWerxs/rlibusenet?color=f6b02e)](https://github.com/LunarWerxs/rlibusenet/stargazers)
[![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

[rbittorrent](https://github.com/LunarWerxs/rbittorrent)
· [Website](https://rbt.lunarwerx.com/)
· [Report an issue](https://github.com/LunarWerxs/rlibusenet/issues)

</div>

## TL;DR

- **NNTP over TLS:** Pooled connections with multi-provider failover and clean retry handling.
- **Fast yEnc decoding:** Streams and verifies CRC32 checksums directly from article payloads.
- **PAR2 verification & repair:** Accelerated GF16 Reed-Solomon repair for missing or damaged blocks.
- **Built-in archive unpack:** Native RAR, ZIP, and 7z extraction in one job pipeline.
- **SABnzbd compatibility:** Exposed inside **[rbittorrent](https://github.com/LunarWerxs/rbittorrent)** so Sonarr and Radarr drop right in.

## Overview

```rust,no_run
let providers = rlibusenet::provider::load()?;
let nzb = rlibusenet::nzb::parse(&std::fs::read("post.nzb")?)?;
let report = rlibusenet::fetch::download(
    &nzb,
    &rlibusenet::fetch::Selection::all(),
    &providers,
)?;
```

## Storefront Note

This repository hosts public documentation, licensing, and the issue tracker for `rlibusenet`. The library source code stays private. For end-user installers and desktop/Web UI issues, visit **[LunarWerxs/rbittorrent](https://github.com/LunarWerxs/rbittorrent)**.

## Licensing

- **Proprietary, All Rights Reserved** by **LunarWerx LLC**: see [LICENSE](LICENSE).
- Free for personal and qualified non-profit use when run inside official `rbittorrent` builds.
- Commercial SDK, OEM, and enterprise licensing: see [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) and [rbt.lunarwerx.com/business](https://rbt.lunarwerx.com/business).
