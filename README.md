![MYCE (YCE) coin and chain guides](assets/myce-wallet-guide-hub-banner.png)

# MYCE (YCE) Guide: Coin, Chain, Staking and Masternodes

Ten guides on the MYCE coin, the Scrypt chain, staking, masternodes and the block explorer.

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


> The MYCE chain runs on Scrypt and Proof of Stake, with a block about every 60 seconds and a maximum supply of 250,000,000 YCE.

## What the MYCE (YCE) guides cover

This repository explains the network behind MYCE WALLET in plain words. One group of pages covers the coin and the chain: what MYCE is, what the YCE ticker means, how Scrypt blocks and Proof of Stake work, and how to tell this project apart from other wallets with similar names. The other group covers the ways holders take part: staking from the wallet and running a masternode with 100,000 YCE as collateral.

The guides also cover the tools around the chain. The block explorer reads the public MYCE chain and shows blocks, transactions and addresses. The node guides point to the myce-docker repository for the host side of a masternode. Every page names the wallet release it assumes and the facts it uses, so you can check a claim against the chain rules.

The key chain facts stay the same across the pages: ticker YCE, algorithm Scrypt, block time 60 seconds, staking age 6 hours, retarget 60 seconds, masternode collateral 100,000 YCE, private transactions and atomic swaps supported, maximum supply 250,000,000 YCE.

## Start with the coin and the chain

The [MYCE (YCE) explainer](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-what-is-it.md) sets out the coin, the chain and the wallet in one page, including the short history from Mycellium to the MYCE name. The [MYCE (YCE) coin guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-coin.md) covers the ticker, the supply cap and what holders do with the coin. The [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md) explains how a block is added, how Proof of Stake and masternodes secure the chain and which privacy features the chain supports. The [YCE wallet guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-wallet.md) describes the desktop app that holds YCE and how to begin. The [MYCE vs Mycelium comparison](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-vs-mycelium-wallet.md) explains why the two products with similar names are not related.

## Stake YCE and run a masternode

The [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md) explains how staking works in the wallet, the 6-hour staking age and what a synced, open wallet needs. The [MYCE WALLET staking fixes](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking-not-working.md) list the checks to run when the stake minter does not start. The [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md) explains the role of a masternode, the 100,000 YCE collateral and how block rewards reach operators. The [MYCE masternode setup guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md) covers the wallet side, the node host and the check in the explorer.

## Check the chain on the explorer

The [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) shows how to look up a transaction ID, an address or a block, and how node operators confirm the block height of a node.

## How the chain facts show up in the wallet

The chain rules are not only numbers on a page. The 60-second block time is why a send usually confirms after a few blocks, as the confirmation count rises on the transaction in the wallet. The 6-hour staking age is why coins that just arrived wait before they can stake. The 100,000 YCE masternode collateral is why a masternode operator keeps that amount in one wallet. The 250,000,000 YCE maximum supply caps the coins the chain will ever create. The [MYCE WALLET v3.0.5 release details](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-v3-0-5.md) list the same figures for the current wallet version, and the [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md) explains each one.

## Questions readers ask

### What does the YCE ticker stand for?
YCE is the ticker of the MYCE coin. MYCE is the project and network name, and the [MYCE (YCE) coin guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-coin.md) explains the supply and the chain rules.

### Can I stake without a masternode?
Yes. Any synced, open wallet with coins past the 6-hour staking age can take part in staking. The [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md) explains how.

### Why does a masternode need 100,000 YCE?
That amount is the collateral rule of the chain. The [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md) explains that the collateral stays in your own wallet.

### Is the Mycelium wallet the same as MYCE WALLET?
No. MYCE WALLET is the desktop wallet for the MYCE (YCE) chain, while the Mycelium wallet is a separate app for another coin.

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


## About and license

These guides describe the MYCE (YCE) chain and the MYCE WALLET desktop app in the myce-network GitHub account. The written pages in this repository follow the project documentation under the MIT license of the main repository; read the LICENSE file there for the full terms.
