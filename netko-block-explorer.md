![Netko block explorer guide](assets/netko-wallet-guide-article-banner.png)

# How to Use a Netko Block Explorer

Look up addresses, transactions and block heights without exposing keys.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To compare against the chain, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A Netko block explorer is a public search engine for the chain. Paste an address, transaction ID or block height and read the balance, confirmations and timestamps. The explorer shows public data only, so never paste a private key or passphrase into it. Use it to confirm a payment if the wallet and the network appear to disagree.

<!-- ARTICLE-BODY-BEGIN -->

## Finding a Netko Explorer and Block Details
Run your own official build from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and use the explorer page to cross-check what you see. The netko-project account hosts an explorer repository, and a long-running public Netko explorer at chainz.cryptoid.info/netko also lists blocks. Open a block to see its height, hash, timestamp and transactions.

The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md">Netko blockchain explainer</a> describes the block fields in plain language for new users.

## Looking Up an Address or a Transaction
Type a Netko address into the search box to see its confirmed balance and transaction list. Paste a transaction ID to see inputs, outputs and the number of confirmations. For exchange deposits, send the transaction ID to support if the credit is late; the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-exchange-guide.md">Netko exchange guide</a> covers that process.

If you see an output you did not expect, read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md">Netko transaction output explainer</a> about change.

## Comparing Explorer Data with Your Wallet
A synced node and the explorer should agree on heights and balances. If they differ, your node is behind or on another branch. Finish the sync, then compare again. When the explorer shows coins as moved but your history does not, resync and repeat the check before you assume a problem with the coins.

## Privacy and Safety on Public Explorers
Every lookup you make on a public explorer is visible to that site. Avoid pasting addresses that link your identity to a balance on a site you do not trust. Never enter a private key, a passphrase or a wallet.dat file anywhere on an explorer page. The explorer needs only public addresses and transaction IDs.

## FAQ

### Can an explorer move my coins?
No. It reads public chain data. It never holds your keys.

### Why does an explorer show a different balance?
Your wallet is probably still syncing or holding unconfirmed coins. Compare the height first.

### Do I need an account for a block explorer?
No. Lookups are read-only and need no sign-up.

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
- [Netko transaction output explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md)
- [Netko blockchain explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md)
- [Netko exchange guide](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-exchange-guide.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
