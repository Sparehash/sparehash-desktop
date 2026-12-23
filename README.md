<p align="center">
  <a href="https://sparehash.com"><img src="https://raw.githubusercontent.com/Sparehash/sparehash-desktop/main/.github/logo.png" alt="SpareHash" width="280"></a>
</p>

<p align="center"><strong>SpareHash for Windows, macOS and Linux.</strong></p>

<p align="center">
  <a href="https://github.com/Sparehash/sparehash-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/Sparehash/sparehash-desktop" alt="Release"></a>
</p>

[SpareHash](https://sparehash.com) is an opt-in app that uses your computer's spare CPU time to mine Monero (XMR) and pays you for it. You choose when it runs: only while the computer is idle, with a CPU limit, and you can stop or remove it at any time. Earnings, devices and payouts are managed on <https://sparehash.com>.

This repository hosts the **downloadable installers** (see [Releases](https://github.com/Sparehash/sparehash-desktop/releases)), the Unraid template, and the licence notices. It does not contain SpareHash source code.

## Download (v0.1.4)

| System | File | Size | SHA-256 |
| --- | --- | --- | --- |
| Windows 10/11 (64-bit) installer | [`SpareHash-windows-amd64.msi`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.4/SpareHash-windows-amd64.msi) | 3.8 MB | `3c7a0ed82d30802a09e52ae68a4536bbcadcd4f1a09a224ba5c4077b806908d3` |
| Windows portable bundle | [`SpareHash-windows-amd64.zip`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.4/SpareHash-windows-amd64.zip) | 3.6 MB | `beb35241b70c89a212e342b7aa511830a23b341a92b18e428895766b2210ac04` |
| macOS 12+ (Apple Silicon and Intel) | [`SpareHash-macos.dmg`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.4/SpareHash-macos.dmg) | 7.6 MB | `04bbcf63e404014dd170669e9699e276f819a9f563caaec3014a9ef992f894e9` |
| Linux x86-64, any distribution | [`SpareHash-linux-amd64.AppImage`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.4/SpareHash-linux-amd64.AppImage) | 4.2 MB | `9126be30c67a803aa26f400be0c168409c25142b27a2e4ad3b46c5971e808e32` |
| Debian / Ubuntu x86-64 | [`SpareHash-linux-amd64.deb`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.4/SpareHash-linux-amd64.deb) | 3.2 MB | `46e70c2933275ee656cf6230f95207266683537ca9f51cb278ae85d4c8cc741e` |

All checksums are also in [`SHA256SUMS`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.4/SHA256SUMS). Verify a download with `sha256sum -c SHA256SUMS` (Linux), `shasum -a 256 -c SHA256SUMS` (macOS) or `Get-FileHash` (Windows PowerShell).

## System requirements

- **Windows:** Windows 10 or 11, 64-bit, Microsoft WebView2 runtime.
- **macOS:** macOS 12 or later, Apple Silicon or Intel.
- **Linux:** 64-bit (x86-64), Ubuntu, Debian, Fedora or Arch, with GTK 3 and WebKitGTK 4.1 (`libwebkit2gtk-4.1-0`). Built against glibc 2.34 symbols (Ubuntu 22.04 / Debian 12 or newer).

## Unsigned build

These builds are **unsigned** for now, so your system shows a standard warning the first time you open them.

- **Windows SmartScreen:** if you see "Windows protected your PC", click **More info**, then **Run anyway**.
- **macOS Gatekeeper:** open **Applications**, right-click (or Control-click) SpareHash, choose **Open**, and confirm. If macOS still blocks it, go to **System Settings > Privacy & Security** and click **Open Anyway**.

Install guides: <https://sparehash.com/docs/install>. If your antivirus flags mining software, see <https://sparehash.com/docs/antivirus>.

## Headless miner for servers (Docker)

`sparehash-cli` ([binaries and releases](https://github.com/Sparehash/sparehash-cli)) is the same miner without a window, for Linux servers and NAS boxes. The image is for `linux/amd64`.

```sh
docker run -d --name sparehash --restart unless-stopped --cpus 2 \
  -e SPAREHASH_PAIR_CODE=SH-XXXX-XXXX -e SPAREHASH_ACCEPT_TERMS=yes \
  -v sparehash:/data ghcr.io/sparehash/sparehash-cli:latest
```

Get the pair code from your dashboard (Devices > Add another computer). Guide: <https://sparehash.com/docs/headless>.

### Unraid

Add the template by URL in the Unraid Docker tab (Add Container, paste into *Template*):

```
https://raw.githubusercontent.com/Sparehash/sparehash-desktop/main/unraid/sparehash.xml
```

## Links

- Releases: <https://github.com/Sparehash/sparehash-desktop/releases>
- Headless CLI: [`@sparehash/cli`](https://www.npmjs.com/package/@sparehash/cli) (npm), [`sparehash-cli`](https://pypi.org/project/sparehash-cli/) (PyPI), <https://github.com/Sparehash/sparehash-cli> · Docker image: <https://github.com/orgs/Sparehash/packages/container/package/sparehash-cli>
- Developers: [`@sparehash/sdk`](https://www.npmjs.com/package/@sparehash/sdk), [`sparehash`](https://pypi.org/project/sparehash/), [`@sparehash/mcp`](https://www.npmjs.com/package/@sparehash/mcp)
- Docs: <https://sparehash.com/docs/install>
- Website: <https://sparehash.com>
- Support: <https://sparehash.com/help> or support@sparehash.com

## Licences

SpareHash is provided under the [Terms of Service](https://sparehash.com/terms) (see [`LICENSE`](LICENSE)). It runs the open-source **XMRig** miner (GPL-3.0) as a separate process. The licence text and the written offer of corresponding source code are in [`XMRIG-GPL-3.0.txt`](XMRIG-GPL-3.0.txt); the source of the pinned release is at <https://github.com/xmrig/xmrig/releases/tag/v6.22.2>.
