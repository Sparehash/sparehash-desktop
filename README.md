<p align="center">
  <a href="https://sparehash.com"><img src="https://raw.githubusercontent.com/Sparehash/sparehash-desktop/main/.github/logo.png" alt="SpareHash" width="280"></a>
</p>

<p align="center"><strong>SpareHash for Windows, macOS and Linux.</strong></p>

<p align="center">
  <a href="https://github.com/Sparehash/sparehash-desktop/releases/latest"><img src="https://img.shields.io/github/v/release/Sparehash/sparehash-desktop" alt="Release"></a>
</p>

[SpareHash](https://sparehash.com) is an opt-in app that uses your computer's spare CPU time to mine Monero (XMR) and pays you for it. You choose when it runs: only while the computer is idle, with a CPU limit, and you can stop or remove it at any time. Earnings, devices and payouts are managed on <https://sparehash.com>.

This repository hosts the **downloadable installers** (see [Releases](https://github.com/Sparehash/sparehash-desktop/releases)), the Unraid template, and the licence notices. It does not contain SpareHash source code.

## Download (v0.1.3)

| System | File | Size | SHA-256 |
| --- | --- | --- | --- |
| Windows 10/11 (64-bit) installer | [`SpareHash-windows-amd64.msi`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.3/SpareHash-windows-amd64.msi) | 3.5 MB | `e90b44b5a0108ff5276c39c8661ee56468e2c2c13a54a062d6a3e1c761bb2120` |
| Windows portable bundle | [`SpareHash-windows-amd64.zip`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.3/SpareHash-windows-amd64.zip) | 3.3 MB | `412dbe70ea0d7cf3474535247ddc33de5f24d9e82a6e3971dfeafd3f33004a09` |
| macOS 11+ (Apple Silicon and Intel) | [`SpareHash-macos.dmg`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.3/SpareHash-macos.dmg) | 7.1 MB | `8cc8e035f8e31100694dd776ef002ef216d37f4c9c1866fecd34c025e53e69d0` |
| Linux x86-64, any distribution | [`SpareHash-linux-amd64.AppImage`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.3/SpareHash-linux-amd64.AppImage) | 3.9 MB | `df2ddbf5b7943a03c5ef8cf6bcc6a80cda15fccdd9386103f5fc316dca8ee04e` |
| Debian / Ubuntu x86-64 | [`SpareHash-linux-amd64.deb`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.3/SpareHash-linux-amd64.deb) | 3.3 MB | `dfb213998e49462f8a92865780f42482758bd87193ff89103e4e017218c97d4c` |

All checksums are also in [`SHA256SUMS`](https://github.com/Sparehash/sparehash-desktop/releases/download/v0.1.3/SHA256SUMS). Verify a download with `sha256sum -c SHA256SUMS` (Linux), `shasum -a 256 -c SHA256SUMS` (macOS) or `Get-FileHash` (Windows PowerShell).

## System requirements

- **Windows:** Windows 10 or 11, 64-bit, Microsoft WebView2 runtime.
- **macOS:** macOS 11 or later, Apple Silicon or Intel.
- **Linux:** 64-bit (x86-64), Ubuntu, Debian, Fedora or Arch, with GTK 3 and WebKitGTK 4.1 (`libwebkit2gtk-4.1-0`). Built against glibc 2.34 symbols (Ubuntu 22.04 / Debian 12 or newer).

## Unsigned build

These builds are **unsigned** for now, so your system shows a standard warning the first time you open them.

- **Windows SmartScreen:** if you see "Windows protected your PC", click **More info**, then **Run anyway**.
- **macOS Gatekeeper:** open **Applications**, right-click (or Control-click) SpareHash, choose **Open**, and confirm. If macOS still blocks it, go to **System Settings > Privacy & Security** and click **Open Anyway**.

Install guides: <https://sparehash.com/docs/install>. If your antivirus flags mining software, see <https://sparehash.com/docs/antivirus>.

## Headless miner for servers (Docker)

`sparehash-cli` ([binaries and releases](https://github.com/Sparehash/sparehash-cli)) is the same miner without a window, for Linux servers and NAS boxes. The image is multi-arch (`linux/amd64`, `linux/arm64`).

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
