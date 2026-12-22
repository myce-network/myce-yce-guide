![MYCE masternode guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Masternode: 100,000 YCE Collateral Explained

What a MYCE masternode is, what it needs and how operators earn rewards.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the current MYCE WALLET release</a> before you assemble the wallet side of a masternode.

A MYCE masternode is an always-on computer that helps secure and run the MYCE network. Running one requires a collateral of 100,000 YCE held in your own wallet and a node that stays online. Masternodes work alongside stakers under Proof of Stake. The collateral stays yours; the node provides the service.

<!-- ARTICLE-BODY-BEGIN -->

## What a masternode does

The MYCE chain uses Proof of Stake and masternodes. Masternodes validate and relay network activity around the clock, while stakers with coins in a synced wallet support the chain from their own computers. The two roles work together to keep blocks flowing every 60 seconds.

A masternode is not a mining rig and needs no special hardware. A stable computer or server with a steady internet connection and the official node setup is enough. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md">MYCE blockchain guide</a> explains how the chain uses both roles.

## The 100,000 YCE collateral

The collateral is 100,000 YCE per masternode, and it is not a fee. You hold it in your own wallet, and it stays yours while the node runs. You need the full amount in one wallet you control before the network accepts the node. On this chain the masternode collateral is a fixed rule of the protocol.

The wallet side of the setup is simple: keep the collateral in MYCE WALLET, make a backup with Wallet > File > Backup Wallet, and keep the computer that holds the wallet secure. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md">MYCE staking guide</a> covers the other way holders support the network with smaller balances.

## How block rewards reach operators

When a masternode is active and the network selects it, the node earns a share of the block reward. The chain decides the reward; MYCE does not set a fixed return and the wallet does not promise income. Keep records of the node and its rewards so you can account for them in your own books.

Running a masternode is a technical task. Follow the <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md">MYCE masternode setup guide</a> and test with a small part of the process before you commit the full collateral.

## Keep the node and the wallet safe

Treat the wallet that holds the collateral like any other MYCE wallet: offline wallet.dat backup, a strong password stored separately and no sharing of wallet details with anyone. Never send collateral to another person or service to run a masternode for you.

Start with the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> for the wallet and the myce-network GitHub account for the node tools.

## FAQ

### How much YCE do I need for a masternode?
A collateral of 100,000 YCE per masternode, held in your own wallet.

### Can I run a masternode and stake at the same time?
Yes. A masternode and staking are separate roles, and the chain treats them as different ways to support the network.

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
- [MYCE masternode setup guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md)
- [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md)
- [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md)
- [Download the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
