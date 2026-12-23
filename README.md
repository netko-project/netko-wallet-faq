![Netko Wallet and Netko Coin answers](assets/netko-wallet-download-staking-sync-safe-bootstrap-hub-banner.png)

# Netko Wallet and Netko Coin Answers: Beginner to Explorer

Plain answers about NETKO, the blockchain, mining, transactions and self-custody.

<p align="center"><a href="https://github.com/netko-project/netko-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


> The desktop wallet is the official self-custody tool for Netko (NETKO) on Windows, macOS and Linux.

## What This Answer Hub Covers

Netko is a coin that launched on 8 March 2017 with no premine and no ICO. It uses the BLAKE2S mining algorithm and runs hybrid proof-of-work and proof-of-stake consensus. This hub answers the questions that come before and after installing the desktop wallet: what the coin is, what the wallet stores, how the blockchain reaches agreement, how mining works, how transactions appear on an explorer, how to move NETKO from an exchange into self-custody and how the desktop wallet compares with other wallet types.

Each article gives a direct answer first, then the detail you need for the next step. Where a question touches a security decision, the article links the matching guide on the netko-wallet-security hub. Where it touches a sync or backup task, it links the netko-wallet-guides hub. All links stay inside this account, and downloads always come from the main repository release page.

## Numbers and Rules to Know First

Netko launched on 8 March 2017 with no premine and no ICO. Mining uses BLAKE2S inside a hybrid proof-of-work and proof-of-stake design. Proof-of-work blocks paid 259 NETKO until block 12,960, with a block time of about ten minutes. Proof-of-stake blocks paid 25 NETKO until block 900,000, with a block time of about five minutes, and from block 900,000 the subsidy is 0.25 NETKO per block plus transaction fees. Peer traffic uses TCP port 25960 and RPC port 25970 stays local. These numbers explain most of the answers on this hub, and each article states the ones that matter for its question.

## Guides by Question Type

- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-coin.md">What is Netko coin</a> covers the launch, BLAKE2S mining and the supply schedule.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md">What is Netko Wallet</a> explains the desktop client, wallet.dat and full-node sync.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-blockchain-explained.md">Netko blockchain explained</a> describes blocks, confirmations and hybrid consensus.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/how-to-mine-netko.md">How to mine Netko</a> covers proof-of-work mining and the wallet setup that goes with it.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-alternative.md">Netko Wallet alternative comparison</a> compares self-custody desktop, web and hardware options neutrally.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md">Netko transaction output higher than sent</a> explains inputs, change and the network fee.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-failed.md">Netko transaction failed</a> lists the causes and the retry steps.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-exchange-guide.md">Netko exchange guide</a> covers markets and moving NETKO into your own wallet.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-block-explorer.md">Netko block explorer guide</a> shows how to check transactions and confirmations.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md">Netko Wallet GitHub guide</a> lists the official repositories and release files.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-deposit.md">How to deposit NETKO into your wallet</a> walks through the receiving address and confirmation wait.
- <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-hardware-wallet.md">Can I store Netko in a hardware wallet</a> states the desktop-only position of the current product.

## Common Problems and Quick Fixes

| Question | First answer |
| --- | --- |
| Where do I get NETKO from an exchange into my wallet? | Copy the receive address, withdraw, then check the transaction with the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-block-explorer.md">Netko block explorer guide</a>. |
| Why does the transaction total look too high? | The total includes change and fee; the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-output-higher.md">transaction output explainer</a> shows the parts. |
| Why did my transaction not confirm? | Read the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-transaction-failed.md">failed transaction fixes</a> and check that the node is synced. |
| Which file is the official wallet? | The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-github.md">Netko Wallet GitHub guide</a> lists the account repositories and release files. |
| Can I use a hardware wallet for NETKO? | The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-hardware-wallet.md">hardware wallet answer</a> explains that the current product is a desktop software wallet. |

## Questions People Ask

### What does NETKO stand for?
NETKO is the ticker of the Netko coin. The coin launched in 2017 and uses BLAKE2S for proof-of-work mining alongside proof-of-stake blocks.

### How many NETKO coins are created per block?
Proof-of-work blocks paid 259 NETKO until block 12,960. Proof-of-stake blocks paid 25 NETKO until block 900,000, and from that height they pay 0.25 NETKO plus fees.

### Is Netko Wallet the only way to hold NETKO?
It is the official self-custody desktop wallet. The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-wallet-alternative.md">neutral comparison article</a> sets out the trade-offs of desktop, web, exchange and hardware storage.

### Do I need to run a miner to use the wallet?
No. The wallet supports sending, receiving and staking. Mining is a separate activity covered in the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/how-to-mine-netko.md">Netko mining guide</a>.

### Where can I check a transaction?
Use the block explorer and paste the transaction id. The <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/netko-block-explorer.md">Netko block explorer guide</a> explains blocks, confirmations, outputs and fees, and notes what the explorer does not show.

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


## About and License

This answer hub is part of the netko-project account. The Netko Wallet source code is open under the MIT License in the main repository; read the LICENSE file there for the full terms. Release files, SHA-256 checksums and release notes live on the <a href="https://github.com/netko-project/netko-wallet/releases/latest">Netko Wallet release page</a>.
