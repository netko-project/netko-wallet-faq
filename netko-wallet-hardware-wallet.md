![Netko Wallet hardware wallet guide](assets/netko-wallet-guide-article-banner.png)

# Does Netko Wallet Support Hardware Wallets?

No hardware integration exists. Here is the stronger offline setup.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the only official wallet, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet does not support hardware wallets. It cannot connect to a Ledger, Trezor or similar device, and there is no Netko app for those devices. Any listing that promises hardware support for Netko Wallet is not from the project. The closest equivalent is cold storage: keep an encrypted wallet.dat and its passphrase offline on separate media.

<!-- ARTICLE-BODY-BEGIN -->

## What Netko Wallet Supports Instead
Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>, a software wallet for Windows, macOS and Linux. It holds keys in wallet.dat, runs a full node, and handles send, receive and staking. It does not open a USB hardware signer or sign transactions on an external device.

The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md">Netko Wallet explainer</a> lists the features that do exist in the desktop build.

## Building Cold Storage Without a Hardware Wallet
Cold storage keeps the key file off any internet-connected machine. Close the wallet, copy wallet.dat to an encrypted USB drive, and store the drive away from your computer. Keep the passphrase on paper in a separate place. When you need to spend, restore the file on a machine you trust, send the coins, then remove the file and refresh the backup.

Review the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup steps</a> for the data folder on each system.

## Spotting Fake Hardware Wallet Offers
No official Netko hardware wallet exists. Treat any device, shop listing or pre-order that claims to store NETKO natively with suspicion. If a seller asks for wallet.dat to transfer coins to the device, it is a theft attempt.

The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Netko Wallet safety guide</a> covers verifying the real software and the risks that remain.

## Keeping an Offline Wallet File Safe
Encrypt the wallet with a strong passphrase before it leaves your computer. Store two copies of wallet.dat on different drives and keep the passphrase separate from both. Test a restore on a spare computer once, then wipe the test machine. A tested backup is worth more than an untested one on a locked drive.

## FAQ

### Can I connect Ledger or Trezor to Netko Wallet?
No. The desktop wallet has no hardware wallet integration.

### Is there an official Netko hardware wallet?
No. Only the desktop wallet is official.

### What is the safest way to hold NETKO offline?
An encrypted wallet.dat on offline media, with the passphrase stored separately and a restore already tested.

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
- [Netko Wallet safety guide](https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md)
- [Netko Wallet explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md)
- [Netko Wallet backup steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
