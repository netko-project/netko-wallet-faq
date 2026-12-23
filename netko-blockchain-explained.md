![Netko blockchain explained guide](assets/netko-wallet-guide-article-banner.png)

# How the Netko Blockchain Works: PoW, PoS and BLAKE2S

How blocks are produced, validated and secured.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To join the network, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

The Netko blockchain is a public ledger of blocks secured by proof of work and proof of stake using the BLAKE2S hash function. Miners produced the early blocks up to block 12,960; stakers have produced blocks since then, with a reward of 0.25 NETKO plus fees after block 900,000. Every wallet validates the chain locally as a full node.

<!-- ARTICLE-BODY-BEGIN -->

## Blocks, Hashes and the BLAKE2S Function
Each block records transactions and the hash of the previous block, linking the chain end to end. Netko uses BLAKE2S for its proof-of-work hash. To follow the blocks yourself, start from the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a> and look up any height or address on a Netko block explorer.

The full reward history is on the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-coin.md">Netko coin summary</a> page for NETKO.

## Proof of Work, Proof of Stake and the Reward Eras
Proof of work rewarded miners with 259 NETKO per block up to block 12,960. Proof of stake then rewarded stakers with 25 NETKO per block until block 900,000, and pays 0.25 NETKO plus fees from there. Proof-of-stake blocks are signed by wallets holding mature coins. For how that works in the desktop app, read the <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md">Netko Wallet staking guide</a>.

For mining basics in the earlier era, see the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/how-to-mine-netko.md">Netko mining explainer</a>.

## How a Transaction Moves Through the Network
You create a transaction in the wallet, sign it with your keys, and broadcast it to connected peers. Peers relay it, and the next block producer includes it. A transaction becomes final as later blocks build on top of it. The wallet shows pending coins until the network confirms them, which is why a synced node matters.

## Nodes, Peers and Ports
Netko Wallet runs a full node: it connects to peers on TCP port 25960 and offers a local RPC interface on port 25970. Each node checks every block against the consensus rules, so a node on an old build can reject valid new blocks. Menus, balance and staking live in the wallet that ships with the node.

## FAQ

### Who secures the Netko network?
Proof-of-stake block producers and every full node that validates blocks independently.

### What hash does Netko use?
BLAKE2S.

### Is the Netko ledger public?
Yes. Every block and transaction is visible on the public Netko explorer.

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
- [Netko coin summary](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-coin.md)
- [Netko mining explainer](https://github.com/netko-project/netko-wallet-faq/blob/HEAD/how-to-mine-netko.md)
- [Netko Wallet staking guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-staking.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
