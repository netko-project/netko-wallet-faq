![Netko Wallet GitHub guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet on GitHub: Source, Releases and Repositories

What the netko-project account hosts and how to read it.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To install a published build, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

The source code and official builds live on the netko-project GitHub account. The main repository is netko-wallet, released under the MIT license, with release tags up to v1.0.0.4. The same account hosts bitcoin-seeder, explorer and piNETfi. Read the release notes, compare tags and report bugs in the issue tracker; never run binaries from unknown mirrors.

<!-- ARTICLE-BODY-BEGIN -->

## Browsing the netko-wallet Repository
Open the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> page and follow the source link to the tag for that build. The repository holds the desktop wallet code, the build files for Windows, macOS and Linux, and the MIT license. Watch the repository to get notified when a new release is published.

The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download page</a> lists the three packaged files for every supported system.

## Checking Release Tags Against Your Build
Open Help, then About in the wallet and note the version. Compare it with the tag on GitHub and read the release notes for that tag. If your build is older, install the new release with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md">Netko Wallet update guide</a> and confirm the version again after launch. A mismatch between the tag and the running version is a reason to reinstall from the official page.

## Other Repositories on the netko-project Account
Beyond netko-wallet, the account hosts three support projects: bitcoin-seeder, used for peer discovery in the network infrastructure; explorer, the chain explorer code; and piNETfi, a separate project on the same account. Only netko-wallet ships the desktop application that holds your keys. This separation makes it easy to tell which code runs on your computer.

## Verifying a Download Against the Source
Every official file has a SHA-256 value on its release page. Check it with the <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md">Netko Wallet checksum guide</a> and compare the value before you install. If a file claims to come from GitHub but the release page does not list it, do not install it. The issue tracker is the right place for bugs, not for download links.

## FAQ

### What is the main Netko Wallet repository?
netko-wallet on the netko-project GitHub account.

### Is the code open source?
Yes. It is published under the MIT license.

### Where do I report a bug?
Open an issue on the netko-wallet repository and include the version from Help, then About.

<!-- ARTICLE-BODY-END -->

## How to install Netko Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe">netko-wallet-v1.0.0.4-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `fab85bacfb02dc4b89fb00e03f96ea058c460ac90621836bf84d05116d5bce5d`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg">netko-wallet-v1.0.0.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `827fba1b241bbdc233b0380fad3c729b72833f5df615e9f10f3de5335259bd7d`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip && unzip -o app.zip && chmod +x netko-qt && ./netko-qt
```

Manual install:
1. Download <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip">netko-wallet-v1.0.0.4-linux.zip</a>.
2. Extract the archive.
3. Run `netko-qt`.

Check the download: run the command below and compare the result with `d6e8d4ce0d7243f0bb87fbccba32480a01111edeea2a06f7341ebc93c62f75da`.

```bash
sha256sum app.zip
```


## Related guides
- [Netko Wallet download page](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet update guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-update.md)
- [Netko Wallet checksum guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/netko-wallet-checksum.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
