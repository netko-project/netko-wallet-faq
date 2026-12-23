![Netko Wallet deposit guide](assets/netko-wallet-guide-article-banner.png)

# How to Deposit NETKO into Netko Wallet

Get your address, check sync, and receive coins safely.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To receive your first coins, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

To deposit NETKO, open a synced wallet, copy your address from the Receive tab, and send coins to it from the exchange or the other wallet. Wait for the transaction to confirm and for the node to reach the tip. Your balance updates after confirmation. A small test deposit first proves the address is right.

<!-- ARTICLE-BODY-BEGIN -->

## Getting Your Netko Receiving Address
Install the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and wait for the node to finish syncing before you share anything. Open the Receive tab, copy the address, and check its first and last characters.

The wallet can create a new address for each deposit, and the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup guide</a> covers creating and encrypting the wallet that holds the address.

## Sending Coins from an Exchange or Another Wallet
Paste your receiving address into the withdrawal form, enter the amount, and check the withdrawal fee. Send a small test first, then confirm it arrives in your wallet before you send more.

Track the transaction ID in a public explorer; the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download page</a> lists the current packages if the sending side uses a desktop wallet too.

## How Deposits Confirm and Arrive
A deposit moves from pending to confirmed as blocks build on top of it. Your wallet shows the coins after the node validates the block and rescans the address. Exchange withdrawals can take time in the venue's own queue before the transaction is broadcast. If a deposit never arrives, check the transaction ID and the address.

## When a Deposit Does Not Show Up
If the sender has a transaction ID, look it up on the explorer and confirm the destination address and confirmation count. A zero balance while the node is syncing is normal; wait for the current block height.

For a rejected send, read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-failed.md">Netko transaction failed fixes</a>. After the deposit confirms, create a fresh offline backup and stake the coins if you want rewards.

## FAQ

### How many confirmations does a deposit need?
One confirmation shows the coins. Exchanges usually wait for several before crediting a withdrawal.

### Can I reuse one receiving address?
Yes, but creating a new address for each deposit keeps your transaction history easier to read.

### What if I sent NETKO to the wrong address?
Blockchain transactions are irreversible. Contact the recipient if you own that address, and never share your passphrase for help.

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
- [Netko Wallet setup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md)
- [Netko Wallet download page](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko transaction failed fixes](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-failed.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
