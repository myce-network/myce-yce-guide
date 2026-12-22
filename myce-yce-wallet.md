![YCE wallet guide](assets/myce-wallet-guide-article-banner.png)

# YCE Wallet: Which App Holds MYCE (YCE)

The official YCE wallet is MYCE WALLET. Here is what it does and how to begin.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Get the current MYCE WALLET release</a> to hold YCE on Windows, macOS or Linux.

The official YCE wallet is MYCE WALLET, the desktop app for the MYCE chain, published in the myce-network GitHub account. It holds your YCE on your own computer, shows your balance, sends and receives YCE, stakes with your coins and saves a wallet.dat backup. The current version is v3.0.5, with one installer for each platform.

<!-- ARTICLE-BODY-BEGIN -->

## What the YCE wallet does

MYCE WALLET reads the MYCE chain and shows your balance and history. It keeps the keys in your wallet.dat file on your computer, not on a server. You can send YCE to an address you checked, receive YCE on your own address, stake YCE when the wallet is synced and open, and review asset swaps in the built-in exchange screen. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-what-is-it.md">MYCE (YCE) explainer</a> sets out the coin and the chain behind it.

## Set up the YCE wallet for the first time

Download the installer for your platform, check its SHA-256 value and install it. On the first window, choose the folder for your wallet data if you want a custom location, create a password you do not use anywhere else and save the wallet.dat backup to a drive you control with Wallet > File > Backup Wallet. Then let the sync finish. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md">MYCE WALLET setup guide</a> gives the order of the steps.

The first sync is the slow part. Keep the computer awake and the wallet open until progress reaches the end.

## Receive your first YCE

Open the receive screen, copy your receiving address and check it with the sender. Wait for the transaction to appear in the history after a block includes it; the chain adds a block about every 60 seconds. If the balance shows zero after a payment, let the sync finish before you worry. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md">MYCE WALLET download page</a> lists the three installers and their requirements.

## Keep the wallet safe

Save wallet.dat offline, keep the password separate and never type recovery words or a private key into a website or send them to anyone. Make a fresh backup after big changes and keep two dated copies. When the wallet shows a new version in the myce-network account, update from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> and check the new file first.

## FAQ

### Is there a mobile YCE wallet?
The official wallet is the desktop app MYCE WALLET for Windows, macOS and Linux. Download it from the myce-network GitHub release page.

### Which coin does MYCE WALLET hold?
It holds MYCE (YCE) on the MYCE chain. It does not hold Bitcoin or other coins.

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
- [MYCE (YCE) explainer](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-what-is-it.md)
- [MYCE WALLET setup guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-setup.md)
- [MYCE WALLET download page](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md)
- [Get the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
