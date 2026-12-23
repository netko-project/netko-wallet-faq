![Netko transaction output higher guide](assets/netko-wallet-guide-article-banner.png)

# Why Is My Netko Transaction Output Higher Than I Sent?

Change and fee explain the extra output. The recipient got the right amount.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the current wallet, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A Netko transaction spends whole coins and returns the leftover as change to your own wallet. The blockchain therefore shows two outputs: the amount you sent plus the network fee, and a change output back to an address you control. Your total debit is amount plus fee, while the recipient receives exactly the amount you entered. Nothing is lost in the process.

<!-- ARTICLE-BODY-BEGIN -->

## How UTXO Change Works in Netko Wallet
Netko uses unspent transaction outputs, so every coin you own is a discrete output. Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> so the send dialog shows the fee before you confirm. When you send 10 NETKO from a 50 NETKO input, the transaction creates a 10 NETKO output to the recipient and a change output of about 39.99 NETKO back to you, minus the fee.

## Reading the Transaction on an Explorer
Open the transaction in the public Netko explorer and compare its outputs. One output is the recipient address and amount, the other is a fresh change address from your wallet. You can list addresses and outputs with the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-block-explorer.md">Netko block explorer guide</a>. If the recipient says the "output was higher", they are looking at the total input or at your change output, not their credit.

## When a Send Fails or Looks Wrong
A stuck or rejected send can also look confusing while the wallet is syncing or while inputs are immature. Use the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-failed.md">Netko transaction failed fixes</a> to check the node tip, the fee and the address. If the explorer shows the transaction confirmed with the right amount to the recipient, the transfer is complete and your balance already reflects the change.

## Protecting Your Change and Keys
Your change goes to a new internal address, which is one reason a fresh backup matters after you send. File, then Backup Wallet saves every address into the updated wallet.dat. Follow the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md">Netko Wallet backup steps</a> after every outgoing transaction.

## FAQ

### Did I lose the difference?
No. The difference is your change output plus the small network fee.

### Why does the explorer show two outputs?
One pays the recipient and one returns change to your wallet.

### What fee did I pay?
The wallet shows the fee before you confirm, and it becomes an explicit output in the transaction.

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
- [Netko block explorer guide](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-block-explorer.md)
- [Netko transaction failed fixes](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-failed.md)
- [Netko Wallet backup steps](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-backup.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
