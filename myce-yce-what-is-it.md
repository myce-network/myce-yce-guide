![MYCE (YCE) what is it guide](assets/myce-wallet-guide-article-banner.png)

# What Is MYCE (YCE)? Coin, Network and Wallet Explained

The coin, the chain and the desktop wallet in plain words.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> to hold, send and receive YCE on your own computer.

MYCE (YCE) is a digital coin recorded on its own blockchain, the MYCE chain. Ticker YCE, Scrypt algorithm, 60-second blocks, a maximum supply of 250,000,000 YCE. Holders keep and move YCE in MYCE WALLET, the official desktop app for Windows, macOS and Linux. You do not need an account with anyone to hold or send it.

<!-- ARTICLE-BODY-BEGIN -->

## What MYCE (YCE) is in one minute

MYCE is the name of the network and the project; YCE is the ticker of its coin. The chain runs on Proof of Stake with masternodes, and it records every balance and transfer on computers around the world rather than in a bank. The wallet reads that record and lets you send YCE from addresses you control.

MYCE is not a bank and not an investment product. The wallet does not give financial advice and does not predict prices. You hold the keys, and the backup you make is the one that restores access.

## The coin, the chain and the wallet

Three parts work together. The chain holds the ledger. The wallet is the desktop program that holds your addresses and keys and shows your balance. The coin YCE is the unit you send, receive and stake. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-coin.md">YCE coin guide</a> covers the coin basics, the ticker and the supply figures.

The official app for YCE is MYCE WALLET. It runs on Windows, macOS and Linux and connects straight to the MYCE network. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-wallet.md">YCE wallet guide</a> explains how the desktop wallet holds YCE and how to set it up.

## Who keeps the network running

The project is maintained through the myce-network GitHub account, where the wallet source code, the releases and the block explorer are published. Updates arrive as new releases in that account, and the current version is v3.0.5. Holders support the network by keeping a synced wallet open for staking and, for masternodes, by running an always-on node with 100,000 YCE as collateral.

You never need to send your coins to anyone to take part. Start with the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> to run the official wallet on Windows, macOS or Linux. Staking and holding happen in your own wallet.

## A short history: Mycellium, MYCE and the swap

The chain began in December 2017 under the name Mycellium. In May 2018 the project rebranded to MYCE (YCE), and the network moved through a coin swap and a chain upgrade during 2018. The wallet line reached version 3.0.x and the current release is v3.0.5 on the myce-network account. The name Mycellium is not the same as the Mycelium wallet, a different product for Bitcoin; the <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-vs-mycelium-wallet.md">MYCE vs Mycelium comparison</a> explains the difference.

## FAQ

### Is MYCE still running?
Yes. The MYCE chain and MYCE WALLET are active. The current release v3.0.5 was published in December 2026 in the myce-network GitHub account, and the block explorer repo is in the same account.

### What is myce crypto?
MYCE crypto means the MYCE (YCE) coin and its own blockchain. Use the desktop wallet to hold and send YCE, and check blocks and transactions in the MYCE block explorer.

<!-- ARTICLE-BODY-END -->

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```


## Related guides
- [YCE coin guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-coin.md)
- [YCE wallet guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-wallet.md)
- [MYCE vs Mycelium comparison](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-vs-mycelium-wallet.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
