![Qtum Wallet desktop wallet and full node](assets/qtum-wallet-core-staking-swap-download-app-banner.png)

# Qtum Wallet: Desktop Wallet and Full Node

Qtum Core Wallet for Windows, macOS and Linux with QTUM and QRC20 support, staking, built-in swaps and a full node.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 checksum |
| --- | --- |
| [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) | `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6` |
| [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) | `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5` |
| [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) | `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e` |
<!-- SHA256-END -->


> Qtum Wallet keeps your keys and your coins on your own computer and checks everything against the Qtum blockchain.

## What Qtum Wallet does for you

Qtum Wallet keeps your keys and your coins on your own computer. The program is a full node, so it downloads and checks the Qtum blockchain, shows your balance from the chain and broadcasts every transaction itself. There is no online account to register and no company holding your funds.

The wallet sends and receives QTUM and QRC20 tokens. It stakes QTUM from your own machine and can create blocks for the network. A built-in swap converts between QTUM, BTC and USDT on the Ethereum (ERC-20), TRON (TRC-20) and Qtum (QRC-20) networks. For developers, the same program creates and interacts with smart contracts and includes regtest and testnet modes.

Your wallet is protected by a backup file and a recovery phrase shown during setup, by an optional passphrase, and by SegWit addresses in p2sh-segwit and bech32 formats. Prune mode keeps the full node usable on a smaller disk.

## Start with the right guide

### Install, verify and set up

- [What Qtum Wallet is and what it does](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md) introduces the application, the node and the network in plain words.
- [Download Qtum Wallet for Windows, macOS and Linux](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-download.md) lists the official installer for each platform.
- [Verify the download with SHA-256](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-verify-download.md) shows how to compare the file hash with the published value.
- [Install Qtum Wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-install.md) walks through the installer on each platform.
- [Create a new wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-create-wallet.md) covers the first run and the recovery phrase.
- [Back up your wallet](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-backup.md) saves the wallet file and the recovery phrase in the right order.
- [Encrypt the wallet with a passphrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-encrypt.md) adds the passphrase that protects the wallet file.
- [Restore from the seed phrase](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-seed-phrase.md) brings a wallet back on a new computer.

### Hold QRC20 tokens and run the node

- [Add a QRC20 token](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-add-qrc20.md) shows the steps and the details a token needs.
- [QRC20 vs ERC20](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-qrc20-vs-erc20.md) explains how the two token standards differ on Qtum.
- [Legacy ERC-20 QTUM tokens](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-legacy-erc20.md) explains the 2017 token sale tokens and the closed conversion window.
- [Run a full node](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md) covers disk space, connections and the first sync.
- [Pruned mode](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-pruned-mode.md) reduces disk use and explains what prune mode changes.
- [Regtest mode](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-regtest.md) creates a private test network on your machine.
- [Testnet mode](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-testnet.md) connects the wallet to the public test network.
- [Smart contracts](https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-smart-contracts.md) covers the contract tools and the limits to design around.

### Stake QTUM

- [Stake QTUM in Qtum Wallet](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md) gives the four steps from sync to rewards.
- [When staking rewards arrive](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-rewards-timing.md) explains the probabilistic reward schedule.
- [Super staker delegation](https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-super-staker-guide.md) explains how to assign stake to a staker.

### Swap QTUM, BTC and USDT

- [How Qtum Wallet swaps work](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md) covers the four stages from quote to payout.
- [Swap fees](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-fees.md) breaks down the network fee, the service fee and slippage.
- [Supported swap coins](https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-coins.md) lists the assets and the three USDT networks.

## Common problems and quick fixes

Update first: install the current release from the release page before any deeper fix, because several symptoms end at an old build.

- **The wallet does not sync.** The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">full node setup and disk guide</a> covers space and connections; the <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-not-syncing.md">fixes for Qtum Wallet not syncing</a> cover a height that stops moving.
- **The balance shows zero after a restore.** The chain may still be syncing. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-restore-zero-balance.md">checks for a zero balance after a restore</a> put the steps in order, and a <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-rescan-blockchain.md">blockchain rescan</a> is the next fix.
- **Staking brings no rewards.** The wallet must stay online, synced and unlocked. The <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-unlock-for-staking.md">guide to unlocking for staking</a> and the <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-staking-no-rewards.md">fix for no staking rewards</a> cover the checks.
- **A swap shows as failed.** Open the swap history for the reason code. The <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-failed.md">guide to failed swaps</a> explains each cause, and the <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap-refund.md">refund guide</a> explains when a refund applies.

## Questions people ask

### Is Qtum Wallet the same as Qtum Core Wallet?

Yes. Qtum Wallet is the public name of Qtum Core Wallet, the desktop wallet and full node for the Qtum network. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-what-is.md">introduction to Qtum Wallet</a> lists every task it covers.

### Do I need a separate program to run a full node?

No. The wallet is the full node, so it downloads the chain and checks every balance itself. The <a href="https://github.com/qtum-project/qtum-wallet-guide/blob/HEAD/qtum-wallet-full-node-setup.md">full node guide</a> explains the disk space and connections to plan for.

### Can I stake QTUM with a small balance?

Yes. Any holder can stake, there is no minimum amount, and the chance of rewards grows with the size of the stake. The <a href="https://github.com/qtum-project/qtum-staking-guide/blob/HEAD/qtum-wallet-staking.md">staking guide</a> walks through the setup.

### Does Qtum Wallet swap coins on its own?

Yes. The wallet has a built-in swap for QTUM, BTC and USDT. The <a href="https://github.com/qtum-project/qtum-swap-guide/blob/HEAD/qtum-wallet-swap.md">swap overview</a> explains the stages and where custody sits during settlement.

## How to install Qtum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe">Qtum-core-wallet-v30.4-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg">Qtum-core-wallet-v30.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip && unzip -o app.zip && chmod +x qtum-qt && ./qtum-qt
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip">Qtum-core-wallet-v30.4-linux.zip</a>.
2. Extract the archive.
3. Run `qtum-qt`.

Check the download: run the command below and compare the result with `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e`.

```bash
sha256sum app.zip
```


## About and license

Qtum Wallet is the official Qtum Core Wallet for the Qtum proof-of-stake network. More guides live in the [wallet guide hub](https://github.com/qtum-project/qtum-wallet-guide), the [staking guide hub](https://github.com/qtum-project/qtum-staking-guide) and the [swap guide hub](https://github.com/qtum-project/qtum-swap-guide); related repositories are [qtum-evmone](https://github.com/qtum-project/qtum-evmone) and [qtum-docker](https://github.com/qtum-project/qtum-docker). The project is released under the MIT license; read the [LICENSE file](https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE).
