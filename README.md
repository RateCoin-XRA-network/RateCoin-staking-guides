![Ratecoin Wallet staking guides and how-tos](assets/ratecoin-wallet-xra-guides-hub-banner.png)

# Ratecoin staking guides: coin age, coin control and stake fixes

How XRA staking works in Ratecoin Wallet, one output at a time, from first stake to quiet weeks.

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


> Staking in Ratecoin Wallet happens on your own machine. No pool, no delegation and no deposit.

## What this guide set solves

Staking on the Ratecoin (XRA) chain is decided per output, not per balance. These guides explain the rules in plain words and show how to act on them inside the official Ratecoin Wallet v2.0.0.5 client: the four conditions an output needs, the ten coin age tiers, the four-hour minimum age, the 50-block maturity, coinbase rewards and the 100 XRA minimum stake reward. Every article starts from what you see on screen and ends with the next action.

The hub is written for holders who run Ratecoin Wallet on Windows, macOS or Linux and want to understand what their outputs are doing. The chain is a standalone Proof-of-Stake chain launched in June 2015; the 23 July 2015 hard fork set the three-minute block target and the 256-day stake age cap. Staking never locks your coins, and no percentage on this chain is a yearly return.

The guides follow the order a real holder meets the questions. First the four conditions an output needs and the two clocks that delay it, then the ten age tiers and the one-off rate each pays, then coin control and splitting for the outputs already on the chain. Each article answers its question in the first sentences and names the next action at the end, so you can stop reading as soon as your wallet does what you expected. Commands and download files sit in the table and install section below, shared with the wallet repository.

## Guides by need

**Start staking.** Follow the [staking setup guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md) first, then learn the rules in the [coin age tiers guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-age-tiers.md).

**Fix a quiet wallet.** Run the [six checks for a stake not earning](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md), read what [a quiet week means](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-no-stake-for-days.md) and learn [why uptime changes the odds](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-uptime.md).

**Control the outputs.** Stop or resume one output with the [coin control guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md) and change the mix with the [split output guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-split-output.md).

**Understand the clocks and the rate.** Read [maturity and staking age](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md), the [100 XRA minimum reward](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-100-xra-floor.md), [why 25.6289% is not a yearly return](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-reward-rate.md) and [what a first stake waits for](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-first-stake-wait.md).

**Stay safe while unlocked.** Learn [what unlocking exposes](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-unlock-for-staking.md) before you leave a wallet running on a shared machine.

## Common problems and quick fixes

| Symptom | First fix |
|---|---|
| Nothing stakes after unlocking | Check the six conditions in the [stake not earning guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md) |
| Coins from a stake look idle | Read [maturity and staking age](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md) |
| One output never stakes | Follow the [coin control guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md) |
| Rewards changed, balance did not | Read [a quiet week explained](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-no-stake-for-days.md) |

Before you change any setting, confirm the wallet is synced, unlocked and online, and look at one output row rather than the balance. A stopped output stays stopped until you resume it, and a fresh output cannot stake for four hours. Most quiet wallets are waiting on a clock, not broken.

The first fix for any staking problem is the current v2.0.0.5 release from the release page, because an unsynced or pre-fork client cannot stake at all.

## Questions people ask

### Does staking lock my coins?

No. Staking never locks your coins. They stay yours and stay spendable, with the 50-block maturity on anything a stake pays out.

### Is a stake scheduled at a set time?

No. Selection is a draw that runs with each block, weighted by size and age. Weight raises the odds and never sets a date.

### Why is 25.6289% not a yearly return?

The rate is paid once, when an output stakes, and the clock restarts on the new coins. It is a one-off tier rate, not a yearly figure.

### How long does a first stake take?

There is no fixed wait. Once every condition passes, each block is a new draw, and a small or young balance can wait days.

### How many XRA do I need to stake?

No fixed balance is required and no number guarantees a reward. Your odds depend on your balance, each output's age and how much time the wallet stays online.

## How to install Ratecoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe">rate-coin-wallet-v2.0.0.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `98ffbaf5c60fbb0823ab3b1bf10d202eb0307c20ca76c9305783cf2280ddbe50`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg">rate-coin-wallet-v2.0.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `52946079a7155d513e57eb5caf2dc913cc2b8ee75e1bd4fd3e76591ebbf0e7be`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz && tar -xf app.tar.gz && chmod +x rate-coin-wallet && ./rate-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz">rate-coin-wallet-v2.0.0.5-Linux64.tar.gz</a>.
2. Extract the archive.
3. Run `rate-coin-wallet`.

Check the download: run the command below and compare the result with `2b8151e6b311665a83185e7e59edfad01cd3ef2fb2f6860bf461214bb800d08c`.

```bash
sha256sum app.tar.gz
```


## About and license

These staking guides are published by RateCoin Community for the Ratecoin (XRA) network. Stake on a computer you own and physically control, keep wallet.dat backed up, and never share your passphrase or wallet file. The wallet source is published under the MIT License; read the COPYING file in the main repository for the full text.
