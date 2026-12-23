![Netko coin explained guide](assets/netko-wallet-guide-article-banner.png)

# What Is Netko Coin (NETKO)? Supply, Mining and Staking

The Netko cryptocurrency basics: launch, rewards and consensus.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To hold and stake coins, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko (ticker NETKO) is a peer-to-peer cryptocurrency launched on 8 March 2017 with no premine and no ICO. It uses a hybrid proof-of-work and proof-of-stake design with the BLAKE2S hash function. Proof-of-work blocks paid 259 NETKO up to block 12,960, proof-of-stake blocks paid 25 NETKO to block 900,000, and the reward is 0.25 NETKO plus fees after that.

<!-- ARTICLE-BODY-BEGIN -->

## How Netko Coin Began
Netko went live on 8 March 2017 with an open, fair launch: no premine, no ICO, no pre-sale allocation. The source code is published under the MIT license on the netko-project account. To use the coin, start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and let the desktop wallet sync as a full node.

## The Netko Reward Schedule
Netko pays block rewards in two eras. Proof-of-work blocks up to block 12,960 paid 259 NETKO each. Proof-of-stake blocks then paid 25 NETKO until block 900,000, and from that height the reward is 0.25 NETKO per block plus the transaction fees in the block. The network details sit on the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md">Netko blockchain explainer</a> page.

## Staking Coins and Running the Wallet
You do not need mining hardware to earn block rewards today. Hold coins in the synced desktop wallet, unlock for staking only, and keep the computer online. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a> covers the unlock option, coin maturity and the 0.25 NETKO reward era. The wallet manages keys in wallet.dat on your computer.

## Using NETKO in Practice
To send and receive NETKO, open the wallet, read your address in the Receive tab, and share it. For the software itself, read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md">Netko Wallet explainer</a>. Trading venues that list NETKO vary over time, so check the current markets before you choose one.

## FAQ

### Does Netko have a premine?
No. Netko launched in 2017 with no premine and no ICO.

### What hash function does Netko use?
BLAKE2S.

### Can I still mine Netko?
Proof-of-work rewards ended at block 12,960. New coins now come from proof-of-stake blocks.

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
- [Netko Wallet explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md)
- [Netko blockchain explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md)
- [Netko Wallet staking guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
