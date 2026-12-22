![MYCE blockchain guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Blockchain: How Scrypt, Blocks and Proof of Stake Work

How the MYCE chain records YCE, secures blocks and pays stakers and masternodes.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> to connect your desktop wallet to the MYCE chain.

The MYCE chain is the public network that records every YCE balance and transaction. It uses the Scrypt algorithm, adds a block about every 60 seconds and secures the chain with Proof of Stake and masternodes. The maximum supply is 250,000,000 YCE. Private transactions and atomic swaps are supported features of the chain.

<!-- ARTICLE-BODY-BEGIN -->

## How a block is added to the chain

Transactions wait in a pool until a block includes them. On MYCE a new block arrives about every 60 seconds, so a send usually confirms after a few blocks. Each block points to the one before it, which makes the record permanent once the network accepts it. A confirmed transaction cannot be reversed by a holder, a miner or the project.

The retarget period is 60 seconds, so the chain keeps its block pace steady. The wallet shows the status of each transaction as the chain accepts it.

## Scrypt, Proof of Stake and the wallet

MYCE uses Scrypt and Proof of Stake. Holders keep YCE in MYCE WALLET and leave the wallet open and synced; coins that are old enough can take part in securing the chain and earn rewards. The staking age is 6 hours. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md">MYCE staking guide</a> explains how staking works in the wallet and what a holder needs.

A synced wallet matters for staking because the stake minter needs the current block height. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md">MYCE block explorer guide</a> shows how to check blocks, addresses and transactions.

## Masternodes on the network

A masternode is an always-on computer that helps run the network. Running one needs 100,000 YCE as collateral. Masternodes work with stakers to secure the chain, and the collateral stays in the operator's own wallet. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md">MYCE masternode guide</a> explains the collateral and the role in plain words.

## Features built into the chain

Private transactions are supported: the chain records transfers with the privacy features built into MYCE. Atomic swaps are supported too: they let two parties exchange coins across chains without a central service. The desktop wallet carries these features along with sending, receiving and the exchange screen.

Install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> so the wallet speaks the current chain rules.

## FAQ

### What algorithm does MYCE use?
MYCE uses Scrypt for its proof-of-work base and Proof of Stake for securing the chain.

### What is the block time of MYCE?
The target block time is 60 seconds. A transaction usually confirms after a few blocks.

### Are private transactions and atomic swaps supported?
Yes. Both are supported features of the MYCE chain. Private transactions protect transfer details, and atomic swaps allow cross-chain trades.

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
- [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md)
- [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md)
- [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
