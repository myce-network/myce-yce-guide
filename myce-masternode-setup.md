![MYCE masternode setup guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Masternode Setup: Run a Node Step by Step

Prepare the wallet, bring up the MYCE node and confirm it on the chain.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Install the current MYCE WALLET release</a> on the computer that will hold your masternode collateral first.

A MYCE masternode setup has two sides. The wallet side holds 100,000 YCE as collateral in your own MYCE WALLET and keeps a secure backup. The node side runs an always-on MYCE node on a stable computer or server. When both sides are ready, the network lists the node and you can watch it in the block explorer.

<!-- ARTICLE-BODY-BEGIN -->

## Check the collateral and the wallet

Place 100,000 YCE in a wallet you control on a computer you trust. Save a backup with Wallet > File > Backup Wallet and store it offline. The collateral is not spent; the node just needs proof that the coins are held. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md">MYCE masternode guide</a> explains the role and how rewards reach operators.

Keep the wallet password in a separate place from the backup file. Plan to keep the wallet online only as long as the node needs it, and keep the rest of the time offline if you can.

## Prepare the node computer

Use a computer or server that can stay on and connected day and night. A Linux host is ideal; the myce-network GitHub account includes the myce-docker repo with a Dockerfile for running MYCE nodes in containers. The image exposes the node RPC port 4515 and keeps the chain data in a volume such as /myce/.myce.

Plan one volume and one port per node. The myce-docker README notes a known issue with peer connections when several nodes start at once; stop the running nodes, start the new one, then start the rest, or use the included volume clone helper for extra nodes.

## Start the node and check it in the explorer

Bring up the node with the project Docker setup or a native node build from the myce-network GitHub account. When it runs, check the block height, the connections and the wallet address of the node. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md">MYCE block explorer guide</a> shows how to look up a transaction and an address on chain.

Confirm the node shows as available before you rely on it. If it does not appear, check the port, the firewall and that the node is fully synced.

## Protect the wallet that holds the collateral

The wallet that holds 100,000 YCE is the target of any attacker. Follow the <a href="https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md">MYCE WALLET security checklist</a>: offline backup, strong password, no remote-access tools and no sharing of wallet details. Run the node on a separate machine from the wallet when you can.

When setup ends, keep the node on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> and the myce-network repositories for the node software.

## FAQ

### How fast is the node online?
A synced node on a stable connection comes online quickly. The first chain sync is the slow part, so plan time for it before you count the node as ready.

### Can I run more than one masternode on one server?
Yes, with one port and one data volume per node. Start the nodes one at a time and watch the peer connections of the first one before you add the next.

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
- [MYCE masternode guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode.md)
- [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md)
- [MYCE WALLET security checklist](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-security-checklist.md)
- [Install the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
