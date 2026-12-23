![Ratecoin Wallet staking setup article banner](assets/ratecoin-wallet-staking-article-banner.png)

# How to start staking XRA in Ratecoin Wallet

Sync the wallet, unlock it, stay online, and let the aged outputs take their turn.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Start staking from the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a>, because selection needs a synced, unlocked and online wallet.

Staking XRA means leaving Ratecoin Wallet running, online and unlocked so one of its outputs can be selected to sign a block. There is no delegation and no deposit; the coins stay in your wallet the whole time. Four things must be true at once: the wallet is synced, the output is mature, the output is at least four hours old, and the output has not been stopped from staking.

<!-- ARTICLE-BODY-BEGIN -->

## The four conditions that start a stake

1. The wallet is synced to the chain tip, so it knows the current block.
2. The output is mature: 50 blocks have passed since it arrived or since a stake paid it out.
3. The output is at least four hours old, the Proof-of-Stake minimum age on this chain.
4. The output is not stopped from staking and the wallet is unlocked while it runs.

When all four hold, the output enters a draw that runs with each block, and its weight sets its odds. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-age-tiers.md">Ratecoin Wallet coin age tiers guide</a> explains how amount and age turn into weight.

## Unlock and keep the client online

Open the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a>, wait for the sync to finish, and unlock the wallet with your passphrase. Leave the client open on a machine you own and physically control. Staking stops the moment the client closes or the machine sleeps, and it resumes when the client runs again.

A wallet that is open two hours a day is in the draw for two hours a day. That is why a large output can wait a long time while a smaller one that never sleeps does better.

## Choose which outputs get to stake

Each payment you received sits in the wallet as its own output. You can stop one output from staking while the rest carry on, or split a large output into several smaller ones so something is selected more often. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md">Ratecoin Wallet coin control guide</a> shows where the stop and resume actions live.

If nothing stakes after every condition is met, work through the six checks in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md">stake not earning guide</a> before you change any setting.

## FAQ

### What has to be true before an XRA output can stake?

The wallet must be synced, running, online and unlocked, and the output must be mature, at least four hours old and not stopped from staking.

### Does staking lock my coins?

No. Staking never locks your coins. They stay yours and stay spendable, subject to the 50-block maturity on anything a stake pays out.

### Can I delegate XRA staking to a pool?

No. Ratecoin Wallet stakes from your own machine with your own keys. There is no delegation and no deposit, and the coins stay in your wallet the whole time.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [Ratecoin Wallet coin age tiers explained](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-age-tiers.md)
- [Coin control in Ratecoin Wallet](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md)
- [Ratecoin Wallet stake not earning](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
