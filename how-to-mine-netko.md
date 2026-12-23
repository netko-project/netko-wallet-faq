![Netko mining explained guide](assets/netko-wallet-guide-article-banner.png)

# How to Mine Netko: What Works After Block 12,960

The proof-of-work era is over. Staking now earns the rewards.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To earn rewards today, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

You cannot mine new Netko blocks anymore. Proof-of-work rewards ran only up to block 12,960, paying 259 NETKO per block in the early network. After that the chain moved to proof-of-stake, and from block 900,000 it pays 0.25 NETKO plus fees. To earn NETKO rewards now, you stake coins in the current desktop wallet.

<!-- ARTICLE-BODY-BEGIN -->

## What the Proof-of-Work Era Covered
Netko launched in March 2017 with hybrid proof of work and proof of stake using BLAKE2S. Miners earned 259 NETKO per block for the first 12,960 blocks, then proof-of-work issuance ended. Mining hardware pointed at the chain today earns nothing, because the network no longer pays proof-of-work rewards. Start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> to verify the chain and the current reward values.

## How Mining Worked in the Early Network
During the proof-of-work phase, a mining program connected to a Netko node through the local RPC interface and received block templates. The node ran on port 25970 and peers connected on port 25960. Miners hashed block headers with BLAKE2S until they found a hash below the target, then broadcast the block. Read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md">Netko blockchain explainer</a> for how blocks and rewards fit together.

## Staking as the Current Reward Path
Proof of stake replaced mining for new coins. Sync your wallet, unlock it for staking only, and keep it online with mature coins. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a> covers the unlock option, coin maturity, and the smaller reward after block 900,000. A full node is required, so finish the first sync first.

## Setting Up a Node to Support the Network
Whether you mine on old hardware or stake, the node comes first. Install the release, let it sync, then open Help, then Debug log to confirm peers. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md">Netko Wallet setup guide</a> walks through encryption and addresses.

The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md">Netko Wallet sync time guide</a> explains how to get the node to the current tip faster.

## FAQ

### Can I still mine NETKO with a GPU?
No. Proof-of-work rewards ended at block 12,960. Staking is the current way to earn.

### Do I need a node to stake?
Yes. The desktop wallet includes the full node, and it must be synced.

### What did mining pay?
259 NETKO per proof-of-work block up to block 12,960.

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
- [Netko blockchain explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md)
- [Netko Wallet setup guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-setup.md)
- [Netko Wallet sync time guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-sync-time.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
