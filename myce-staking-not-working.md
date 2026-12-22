![MYCE WALLET staking fixes guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Staking Not Working: Fix the Stake Minter and Sync

Get the stake minter running again with these checks in order.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> first; staking fixes start with the v3.0.5 wallet.

When staking stops, check the sync first: the stake minter needs a wallet that is fully synced with the MYCE chain. Then confirm the computer clock, keep the wallet open and update to the current release. A wallet that fell out of sync usually resumes staking on its own once the sync finishes.

<!-- ARTICLE-BODY-BEGIN -->

## Finish the sync before anything else

Open MYCE WALLET and look at the sync indicator. The stake minter needs the current block height, so it cannot start while the wallet is behind. Keep the wallet open and the computer awake until progress reaches the end. If the sync stalls, the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md">MYCE WALLET sync troubleshooting guide</a> lists the fixes: current release, correct clock, free disk space and a restart.

A wallet that has been offline for a long time needs a longer catch-up before staking resumes. Let it run.

## Check the clock and the wallet state

The chain uses the 6-hour staking age, so coins that arrived recently are not ready yet. Check the system date and time and turn on automatic time sync. Then restart the wallet and leave it unlocked while it runs; staking stops when the program closes.

Also confirm that the wallet holds YCE in the same wallet file you expect. A wallet opened from an old folder or a different wallet.dat file shows a different balance and cannot stake coins it does not hold.

## Update to the current release

Older builds carry old staking code. Close the wallet, take a backup with Wallet > File > Backup Wallet, then install v3.0.5 from the official release page. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md">MYCE WALLET update guide</a> keeps your wallet data during the install and shows how to confirm the new version.

After the update, open the wallet and wait for the sync to finish before you judge the staking status. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md">MYCE staking guide</a> explains how staking works when it runs normally.

## If the minter still does not start

Check the disk space on the wallet drive and restart the computer once more. Then run the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> again and keep the wallet open for a full hour. If the problem stays, describe the wallet version, the sync status and the exact message you see in an issue in the myce-network GitHub account.

## FAQ

### Why did staking stop after I closed the wallet?
Staking runs through the open wallet. When the program closes, the stake minter stops and resumes the next time you open the wallet and the sync is current.

### Does a new deposit stake straight away?
No. The chain uses a 6-hour staking age, so new coins need time in the wallet before they can stake.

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
- [MYCE WALLET sync troubleshooting guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-not-syncing.md)
- [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md)
- [MYCE WALLET update guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-update.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
