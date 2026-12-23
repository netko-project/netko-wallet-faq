![Netko Wallet explainer guide](assets/netko-wallet-guide-article-banner.png)

# What Is Netko Wallet? Desktop Self-Custody for NETKO

A full-node desktop wallet that keeps keys in wallet.dat.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To run your own wallet, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet is the official desktop application for Netko (NETKO) on Windows, macOS and Linux. It is a self-custodial wallet and a full node in one program: your private keys sit in wallet.dat on your computer, the node syncs and verifies the chain, and the interface handles send, receive and staking. There is no web wallet and no seed phrase.

<!-- ARTICLE-BODY-BEGIN -->

## What the Desktop Wallet Includes
Run the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and you get one program that syncs the Netko chain, stores your keys locally, and lets you send, receive and stake NETKO. It connects to peers on port 25960 and opens RPC only on localhost port 25970.

The code is open source under MIT and lives on the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md">Netko Wallet GitHub repository</a>.

## How Netko Wallet Stores Keys
Your keys are generated into wallet.dat in the data directory: %APPDATA%\Netko\ on Windows, ~/Library/Application Support/Netko/ on macOS, and ~/.netko/ on Linux. File, then Backup Wallet saves a copy, and Settings, then Encrypt Wallet protects it with a passphrase. There is no recovery phrase; the file is the backup. For the coin's reward schedule, see <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-coin.md">what Netko coin is</a>.

## What Netko Wallet Does Not Do
Netko Wallet is software for desktop computers only. It does not run in a browser, it does not connect to hardware wallets, and it has no mobile app. There is no cloud account, no server holding keys and no password reset. Anyone who asks for wallet.dat or your passphrase is not working with the project.

## Getting Started with the Official Build
Choose the file for your system on the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download page</a>, verify its SHA-256 value, and install it. The wallet creates a fresh wallet.dat on first launch, then syncs the blockchain, which takes the longest on the first run.

## FAQ

### Is Netko Wallet a web wallet?
No. It is a desktop application for Windows, macOS and Linux.

### Does Netko Wallet use a seed phrase?
No. Keys live in wallet.dat, and you back up that file.

### Is Netko Wallet the same as the Netko coin?
No. Netko is the cryptocurrency; Netko Wallet is the desktop software that holds and stakes it.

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
- [What Netko coin is](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-coin.md)
- [Netko Wallet download page](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko Wallet GitHub repository](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
