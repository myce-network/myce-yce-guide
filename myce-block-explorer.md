![MYCE block explorer guide](assets/myce-wallet-guide-article-banner.png)

# MYCE Block Explorer: Check Transactions, Blocks and Addresses

Look up a YCE payment, a block or a wallet address on the public MYCE explorer.

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


<a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">Run the current MYCE WALLET release</a> first; the wallet gives you the transaction ID the explorer asks for.

The MYCE block explorer is a web page that reads the public MYCE chain. Paste a transaction ID to see whether a payment confirmed, paste an address to see its balance and history, or open a block to see the transactions inside it. The explorer is run from the myce-network GitHub account with Iquidus Explorer 1.4.1 and reads the same chain your wallet syncs with.

<!-- ARTICLE-BODY-BEGIN -->

## Look up a transaction

Open the explorer and paste the transaction ID in the search box. The page shows the amount, the number of confirmations, the addresses that sent and received the coins, and the block that included the transaction. The confirmation count rises as new blocks arrive about every 60 seconds.

Where to find the ID in the wallet: open the transaction in the history and copy the transaction ID from the details. The <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md">MYCE WALLET pending transaction guide</a> explains what each status means while a send waits.

## Look up an address or a block

Paste a receiving address to see its balance and its transaction history. This is how you check whether a payment reached your wallet: compare the address in the explorer with the address in your <a href="https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md">MYCE WALLET receive screen</a>. If they match and the explorer shows the payment, the chain has it and your wallet shows it after the sync finishes.

Open the block list to see the latest blocks with their height and time. A block explorer is useful for checking a node too: compare the block height of the node with the latest block on the page. The <a href="https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md">MYCE masternode setup guide</a> uses this check to confirm that a node is in sync.

## What the explorer cannot tell you

The explorer shows the public chain record. It does not show your wallet password, your wallet.dat file or a private key, and nobody can recover a lost wallet from it. It also does not control your coins: a confirmed transaction stays confirmed, and a transaction the chain has not accepted stays pending.

If a payment does not appear in the explorer after the sender says it went out, ask the sender for the transaction ID. Without an ID there is no transaction to check on the chain.

## Explorer software and the official tools

The MYCE explorer repo uses Iquidus Explorer 1.4.1 under the BSD-3-Clause licence and needs Node.js and MongoDB to host. The public explorer runs the same software. For the wallet side, use the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">current MYCE WALLET release</a> so the transaction IDs and the address format match the explorer.

The explorer is a read-only window into the chain. Keep your keys in MYCE WALLET and never type a recovery phrase or private key into an explorer page.

## FAQ

### How do I see if a pending transaction confirmed?
Paste its transaction ID in the explorer and read the confirmation count. A confirmed transaction also has a block number on the same page.

### Can the explorer show my balance?
Paste your receiving address into the search box to see the public balance and history of that address, after the chain has recorded it.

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
- [MYCE WALLET pending transaction guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-pending-transaction.md)
- [MYCE WALLET receive screen guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md)
- [MYCE masternode setup guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md)
- [Run the current MYCE WALLET release](https://github.com/myce-network/myce-desktop-wallet/releases/latest)
