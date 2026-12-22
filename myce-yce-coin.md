![YCE coin guide](assets/myce-wallet-guide-article-banner.png)

# YCE Coin: A Plain Guide to the MYCE Coin

The YCE coin in numbers: ticker, maximum supply, block time and staking.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Run the current MYCE WALLET release</a> to hold, send and stake YCE on your own computer.

YCE is the native coin of the MYCE chain. The ticker is YCE, the maximum supply is 250,000,000 coins, the algorithm is Scrypt and a block arrives about every 60 seconds. Holders use YCE to send value, to stake and, with 100,000 YCE, to run a masternode. The coin is created by the chain and held in MYCE WALLET.

<!-- ARTICLE-BODY-BEGIN -->

## YCE in numbers

The supply cap is 250,000,000 YCE, fixed in the chain rules. New coins enter through block rewards that go to stakers and masternodes. The block time is 60 seconds and the retarget period is 60 seconds. The staking age is 6 hours and masternode collateral is 100,000 YCE. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md">MYCE blockchain guide</a> explains how the chain produces blocks and pays rewards.

## What holders do with YCE

Holders keep YCE in MYCE WALLET and send it to an address they checked, receive it on their own address and stake it with the wallet open and synced. Staking supports the chain and can earn block rewards under the Proof of Stake rules. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md">MYCE staking guide</a> walks through the conditions and the 6-hour staking age.

Operators who hold 100,000 YCE and run an always-on node can run a masternode instead. The collateral stays in their own wallet and the node serves the network.

## Where YCE comes from

The MYCE chain began in December 2017 as Mycellium and rebranded to MYCE (YCE) in May 2018. The project moved through a coin swap and a chain upgrade in 2018. Today the wallet, the explorer and the node tools are published in the myce-network GitHub account. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-yce-what-is-it.md">MYCE (YCE) explainer</a> gives the full story in plain words.

## What YCE is not

YCE is not a share, a bond or a promise of income. The wallet does not give financial advice and does not predict prices. You hold the keys, so the backup you make and the password you keep decide whether you can reach the coins later. Never send YCE to a "verification" address or a "recovery" service.

Install the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> on your computer to start holding YCE in a wallet you control.

## FAQ

### What is the total supply of YCE?
The maximum supply is 250,000,000 YCE.

### Is YCE the same as MYCE?
MYCE is the project and the network name; YCE is the ticker of its coin. Both names refer to the same chain and wallet.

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
- [MYCE staking guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-staking.md)
- [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md)
- [Run the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
