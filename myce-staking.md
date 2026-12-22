![MYCE staking guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Staking: How Staking Works in the Wallet

Keep the wallet synced and open, and let your YCE support the MYCE network.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Run the current MYCE WALLET release</a> before you stake YCE, so the staking code matches the current chain.

Staking on MYCE lets holders with coins in a synced, open wallet help secure the chain. The chain uses Proof of Stake, and the staking age is 6 hours: coins must be old enough before they can take part. You do not need a masternode to stake. A steady computer, a complete sync and the official wallet are the basics.

<!-- ARTICLE-BODY-BEGIN -->

## What staking needs from you

Open MYCE WALLET on a computer you control and let it finish syncing. Keep the wallet open and the computer awake; staking runs through the wallet and stops when the program closes. The chain also asks for the 6-hour staking age, so a fresh coin needs time in the wallet before it can stake.

Keep the system clock accurate. A wrong clock can stall both the sync and the stake minter.

## How the chain rewards stakers

Proof of Stake secures the chain through holders who keep coins in their wallets, together with masternodes. When a wallet meets the chain rules and the network selects its coins, the wallet receives the block reward. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md">MYCE blockchain guide</a> explains how blocks, Proof of Stake and masternodes fit together.

The wallet shows your balance and history; the chain decides the reward. MYCE does not promise a return or a rate, and the wallet does not give financial advice.

## Keep the wallet synced for staking

Staking depends on the current block height. If the wallet falls behind the chain, the stake minter stops. Check the sync indicator from time to time and keep the computer connected to the internet. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md">MYCE WALLET sync guide</a> covers what to do when progress stops.

A wallet restored from a backup also needs to sync before staking resumes. Wait for the sync to finish and then check the staking status.

## When the stake minter does not start

Most staking problems come from an unfinished sync, an old wallet version or a wrong system clock. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking-not-working.md">MYCE WALLET staking fixes</a> list the checks in order and explain when to install a fresh copy of the current release.

Before long staking sessions, make a backup with Wallet > File > Backup Wallet. Staking does not lock your coins away from you, but a backup keeps the wallet safe if the computer fails. Run the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> for staking so the stake minter follows the current chain rules.

## FAQ

### What is the MYCE staking age?
Six hours. Coins must be at least 6 hours old in the wallet before they can take part in staking.

### Can I stake with a small balance?
Yes. Staking does not need 100,000 YCE; that amount is the collateral for a masternode. Any coins that meet the chain rules can take part in staking.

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
- [MYCE WALLET staking fixes](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking-not-working.md)
- [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md)
- [MYCE WALLET sync guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md)
- [Run the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
