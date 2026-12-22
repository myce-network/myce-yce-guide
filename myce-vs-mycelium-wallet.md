![MYCE vs Mycelium wallet guide](assets/myce-wallet-guide-article-banner.png)

# MYCE vs Mycelium Wallet: Two Different Products

MYCE WALLET and the Mycelium wallet share a similar name and nothing else.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Download the official MYCE WALLET release</a> for the MYCE chain; the Mycelium wallet is a separate app for another coin.

MYCE WALLET and the Mycelium wallet are different products from different teams. MYCE WALLET is the desktop app for the MYCE (YCE) chain, published in the myce-network GitHub account. The Mycelium wallet is a separate Bitcoin wallet. The old name Mycellium for this chain adds to the confusion, so match the name to the coin before you install anything.

<!-- ARTICLE-BODY-BEGIN -->

## Two different products with similar names

MYCE WALLET holds MYCE (YCE), the coin on its own chain with 60-second blocks and Proof of Stake. The Mycelium wallet holds Bitcoin and has no version for the MYCE chain. Installing one never gives you the other, and a wallet.dat file from MYCE WALLET does not open in the Mycelium app.

The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-what-is-it.md">MYCE (YCE) explainer</a> covers the coin, the chain and the wallet in a single page. If that is the coin you hold, MYCE WALLET is the app you need.

## The old Mycellium name

The MYCE chain began in December 2017 under the name Mycellium. In May 2018 the project rebranded to MYCE (YCE), and a coin swap and chain upgrade followed in 2018. Older pages still use the old spelling. A site that calls the project "Mycellium" can still be about this chain, but check the ticker YCE and the myce-network account before you trust it.

## Which wallet to use for YCE

Use MYCE WALLET for YCE. It runs on Windows, macOS and Linux, holds your keys on your own computer, stakes YCE and backs up with Wallet > File > Backup Wallet. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-wallet.md">YCE wallet guide</a> walks through the download and the first run. Do not send YCE to an address from the Mycelium wallet; that app cannot see the MYCE chain.

## Get the right file

Download only from the <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md">MYCE WALLET download page</a> on the official release, and check the SHA-256 value of the file. A fake site that copies the MYCE look is the main risk in this space; the real release page lists the three installers and their values.

Confirm that the page uses the myce-network account and the MYCE name, not the Bitcoin app name. When in doubt, start again from the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a>.

## FAQ

### Is MYCE WALLET the same as Mycelium?
No. MYCE WALLET is for the MYCE (YCE) chain. The Mycelium wallet is a separate app for Bitcoin.

### Was MYCE called Mycellium before?
Yes. The project began as Mycellium in December 2017 and rebranded to MYCE (YCE) in May 2018. The old name is spelled differently from the Bitcoin wallet Mycelium.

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
- [YCE wallet guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-wallet.md)
- [MYCE WALLET download page](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-download.md)
- [Download the official MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
