![Netko Wallet alternative comparison guide](assets/netko-wallet-guide-article-banner.png)

# Netko Wallet Alternatives: Desktop, Exchange and Other Options

A neutral look at the ways to hold NETKO and their trade-offs.

## Downloads - v1.0.0.4

<p align="center"><a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`netko-wallet-v1.0.0.4-win.exe`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`netko-wallet-v1.0.0.4-macos.dmg`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`netko-wallet-v1.0.0.4-linux.zip`](https://github.com/netko-project/netko-wallet/releases/latest/download/netko-wallet-v1.0.0.4-linux.zip) |


To compare the official option first, <a href="https://github.com/netko-project/netko-wallet/releases/latest">download the latest Netko Wallet release</a>.

Netko Wallet is the official desktop wallet for NETKO, and it is the only option that gives you a full node and local keys in wallet.dat. Alternatives are other ways to hold the same coin: keeping NETKO on an exchange, using the same official wallet on another computer, or choosing a wallet from another project. Each trades control for convenience in a different way.

<!-- ARTICLE-BODY-BEGIN -->

## The Official Desktop Wallet as the Baseline
Start with the <a href="https://github.com/netko-project/netko-wallet/releases/latest">current Netko Wallet release</a>, which runs on Windows, macOS and Linux and holds keys locally. It includes send, receive, staking and a full node, with no account and no third party. The trade-off is that you manage wallet.dat, the passphrase and backups yourself.

See the <a href="https://github.com/netko-project/netko-wallet-faq/blob/HEAD/what-is-netko-wallet.md">Netko Wallet explainer</a> for what the desktop app includes.

## Exchange Accounts and Custodial Holding
An exchange holds NETKO in an account you do not control the keys for. That is simpler for buying and selling, and it lets you trade without running a node. The trade-off is custody: the exchange can freeze withdrawals, require identity checks or lose funds, and you cannot stake from an exchange balance. Move long-term holdings to a wallet you control. The <a href="https://github.com/netko-project/netko-wallet-security/blob/HEAD/is-netko-wallet-safe.md">Netko Wallet safety guide</a> explains what self-custody changes.

## Other Wallets and Other Computers
Netko Wallet is the official wallet for the coin, and this project does not publish mobile or web wallets or hardware wallet support. Third-party wallets that claim NETKO support require extra checks: confirm which chain they use, whether they hold NETKO keys or only show balances, and whether they ask for wallet.dat or a passphrase. Installing the official build on a spare computer is often the safer way to separate a balance from your main machine.

## Choosing the Right Option for Your Coins
Match the tool to the job: short-term trading on a venue you trust, long-term holding in a self-custodial wallet with an offline backup. Whichever you pick, download desktop software only from the official page and confirm its hash. The <a href="https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md">Netko Wallet download guide</a> lists the three official packages.

## FAQ

### Is there an official mobile app for Netko?
No. The official wallet is a desktop application for Windows, macOS and Linux.

### Can I keep NETKO on an exchange instead?
Yes, but the exchange controls the keys and staking is not available from the account.

### Do other coins' wallets work with NETKO?
Only if a wallet explicitly supports the Netko chain. Confirm that before sending any coins.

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
- [Netko Wallet download guide](https://github.com/netko-project/netko-wallet-guides/blob/HEAD/netko-wallet-download.md)
- [Download the current Netko Wallet release](https://github.com/netko-project/netko-wallet/releases/latest)
