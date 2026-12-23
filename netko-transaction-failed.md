![Netko transaction failed fix](assets/netko-wallet-guide-article-banner.png)

# Netko Transaction Failed: Why Sends Reject and How to Fix Them

Check sync, coin maturity, fee and address before you resend.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


For the current send code, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

A Netko transaction fails when the node cannot build or broadcast a valid spend. Common causes are an incomplete sync, immature coins, a locked wallet, a fee below the minimum or a malformed address. The coins stay in your wallet when a transaction is rejected. Check the node and the send details, then retry.

<!-- ARTICLE-BODY-BEGIN -->

## Checking Wallet State Before a Send
Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and wait until the node reaches the current block height. Unlock the wallet with your passphrase if it is locked for staking only. Confirm the wallet shows the full balance.

When the block height stalls, repair sync first with the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md">Netko Wallet sync fixes</a>.

## The Common Causes of Failed Netko Sends
Walk through the send rules before you retry:
1. Coins must be mature; staking rewards need confirmations before they can be spent.
2. The address must be a full valid Netko address with no spaces.
3. The amount plus fee must be covered by confirmed outputs.
4. The fee must not be set below the minimum the network accepts.
5. The node must be running and connected to peers.

## Reading the Error and Checking the Transaction
A message about insufficient funds usually means unconfirmed or immature coins, not a missing balance. A missing or invalid address message points to the recipient text. After a broadcast, copy the transaction ID and look it up in the explorer with the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-block-explorer.md">Netko block explorer guide</a>.

For why a successful send shows extra outputs, read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md">Netko transaction output explainer</a>.

## When the Recipient Is an Exchange
Exchanges can reject or delay a deposit when the transaction is unconfirmed, sent during exchange maintenance, or sent with a missing tag the venue requires. Check the deposit rules and the transaction ID, then contact the venue with both. The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-exchange-guide.md">Netko exchange guide</a> covers withdrawals and deposits in both directions.

## FAQ

### Did a failed transaction cost me coins?
A rejected transaction never entered the chain, so your coins stay in the wallet.

### Why can't I spend a staking reward yet?
Newly earned coins need enough confirmations before they become spendable.

### Should I resend with a higher fee?
Confirm the first transaction ID is absent from the explorer before you resend.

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
- [Netko Wallet sync fixes](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-not-syncing.md)
- [Netko exchange guide](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-exchange-guide.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
