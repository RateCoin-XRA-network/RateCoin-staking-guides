![Ratecoin Wallet coin age article banner](assets/ratecoin-wallet-coin-age-article-banner.png)

# Ratecoin Wallet coin age tiers explained

Coin age is the staking weight an output carries, set by ten tiers up to 256 days.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Read coin age on each output inside the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">current Ratecoin Wallet release</a> before you plan any stake.

Coin age is the staking weight an XRA output carries. It grows with the amount and with how long the output has sat unspent, and the wallet shows it as one of ten tiers. The tier sets the one-off stake rate paid if that output is selected, from 0.25% under one day to 25.6289% at 256 days or more. Weight changes the odds; it never guarantees a stake.

<!-- ARTICLE-BODY-BEGIN -->

## What coin age measures

Coin age belongs to individual outputs, not to the wallet balance. A wallet holding a large balance in one old output and a small balance in a recent one is in two different positions at once. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> shows the age, the tier and the staking status on each output row, so you can read all three at once.

Weight is the product of an output's size and how long it has held still. A bigger output carries more weight, and an older output carries more weight, until the cap. The table below shows what each age range pays when the output stakes.

## The ten tiers and the one-off rate

| Output age | One-off stake rate |
|---|---|
| Under 1 day | 0.25% |
| 1 to 2 days | 1% |
| 2 to 4 days | 1.5% |
| 4 to 8 days | 2.25% |
| 8 to 16 days | 3.375% |
| 16 to 32 days | 5.0625% |
| 32 to 64 days | 7.5938% |
| 64 to 128 days | 11.3906% |
| 128 to 256 days | 17.0859% |
| 256 days or more | 25.6289% |

The reward gives a higher rate the longer an output waits. Doubling the days gives a 1.5 times step. The percentage applies once, when the output stakes, and the clock restarts on the new coins. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-reward-rate.md">guide to the stake reward rate</a> explains why the top figure is not a yearly return.

## Why 256 days is the cap

The 23 July 2015 hard fork set the maximum stake age at 256 days. After that the weight stays constant; an output that has waited 300 days carries the same weight as one at 256 days. That cap keeps very old coins from dominating the draw and made the 25.6289% top tier the end of the table.

The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md">guide to maturity and minimum age</a> covers the two clocks that run before an output enters the table at all.

## Splitting resets the clock

Splitting one large output into several smaller ones creates new outputs that start at the bottom of the table. They cannot stake for four hours and then grow from there. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-split-output.md">Ratecoin Wallet split output guide</a> shows when that trade is worth making.

## FAQ

### Does coin age belong to the output or the whole wallet?

Coin age belongs to each output. The wallet balance is only a total and says nothing about the age or weight of the pieces behind it.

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

- [Why 25.6289% is not a yearly return](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-reward-rate.md)
- [Coinbase maturity and staking age](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md)
- [Split a large XRA output](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-split-output.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
