![Netko exchange guide](assets/netko-wallet-guide-article-banner.png)

# How to Buy and Withdraw Netko: Exchange to Wallet Guide

Move NETKO from a trading venue into your own wallet safely.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To hold withdrawn coins, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Cash for NETKO usually goes through a trading venue in two steps: buy bitcoin on an exchange, then trade BTC for NETKO on a market that lists it. From there, withdraw NETKO to your own address. Check the venue's listing, withdrawal fee and network status first, and send a small test amount before a large one.

<!-- ARTICLE-BODY-BEGIN -->

## Choosing a Market That Lists NETKO
Look up NETKO on a price tracker such as CoinMarketCap or CoinPaprika and check which venues show real volume. YoBit has listed a NETKO/BTC pair. Before you send funds, read the withdrawal page for NETKO fees, minimum amounts and maintenance notices.

## Buying and Trading Steps
Open the official <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> page when you are ready to store the coins yourself. The usual route looks like this:
1. Create and verify an account on a venue that lists NETKO.
2. Buy BTC with your local payment method and transfer it to the exchange.
3. Trade BTC for NETKO on the NETKO/BTC pair.
4. Check the NETKO withdrawal fee and minimum on the venue.
5. Withdraw to your own Netko Wallet address.

## Withdrawing NETKO to Your Wallet
Your withdrawal address comes from the Receive tab of a synced wallet; get it right with the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-deposit.md">Netko Wallet deposit guide</a>. Paste the address, check the first and last characters, and send a small test amount first. A confirmed test proves the address works before the rest moves.

The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> covers installing the wallet on your computer if you have not done so yet.

## Reading Fees and Network Confirmations
Venues credit a deposit after a number of confirmations, and they charge a fee on every withdrawal. The wallet fee is separate from the exchange fee. If a send shows extra outputs on the explorer, that is change, as the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md">Netko transaction output explainer</a> describes. Keep a record of each transaction ID in case the venue asks for proof.

## FAQ

### Where can I buy NETKO?
On a trading venue that lists it, usually by buying BTC first. Check current listings and volume before you deposit funds.

### Should I test a withdrawal with a small amount?
Yes. Send a small amount first and confirm it arrives before you move the rest.

### Can I stake coins left on an exchange?
No. Only your own synced wallet can stake, so withdraw coins to stake them.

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
- [Netko Wallet deposit guide](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-deposit.md)
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Netko transaction output explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
