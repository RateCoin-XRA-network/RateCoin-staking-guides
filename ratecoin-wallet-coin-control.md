![Ratecoin Wallet coin control article banner](assets/ratecoin-wallet-coin-control-article-banner.png)

# Ratecoin Wallet coin control: stop or resume one output

Act on a single output, not on the balance, and let the rest keep staking.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Use coin control in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> to stop one output, resume it, or split it.

Coin control is the practice of acting on individual outputs instead of on the balance as a whole. In Ratecoin Wallet it does two things: it stops one output from being selected for staking while the rest carry on, and it splits a large output into smaller ones. Both act on outputs. Neither can be done to a balance, because the chain has never seen a balance.

<!-- ARTICLE-BODY-BEGIN -->

## Why the balance is the wrong unit

Coins arrive in discrete pieces. A wallet that received 40 XRA in June 2015 and 900 XRA last week holds two outputs in entirely different positions: one has months of age behind it, the other is hours old and not yet eligible. Nothing about the total of 940 tells you that.

The per-output view in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> lists each output with its amount, its age, its age tier and its status. That view is where every coin control action starts.

If you want the theory behind the tiers first, the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-age-tiers.md">Ratecoin Wallet coin age guide</a> has the full table.

## Stop one output from staking

Open the per-output view, choose the output you want to keep idle, and use the action labelled stop staking this output. The row changes to stopped, and the rest of the wallet keeps staking. The coins stay spendable and the balance does not move.

Stop an output when you are about to spend it and would rather it did not stake on the way out, or when you keep a long-aged output as a reserve. The stop is a plain selection control, not encryption and not a lock.

## Resume a stopped output

Open the same per-output row and choose resume staking on this output. The output re-enters the draw at its current age and tier, without resetting either clock. An output that has been stopped for months comes back with the age it earned.

If nothing stakes after you resume, work through the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md">six checks for a stake not earning</a> in order. A stopped output is only one of the six causes.

## Split when you want more frequent stakes

Splitting takes one output and produces several that add up to it, minus the transaction fee. More outputs means more chances to be selected, and each stake pays less. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-split-output.md">Ratecoin Wallet split output guide</a> covers the reset and the timing.

What to expect from the mix of outputs you leave staking is explained in the <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-no-stake-for-days.md">guide to no XRA stake for days</a>.

## FAQ

### Is stopping an output a security control?

No. Stopping staking does not encrypt the coins, does not require a passphrase to reverse and does not stop anyone who holds your keys. It only removes that output from staking selection.

### Does stopping an output stop spending?

No. A stopped output stays spendable. The stop keeps the output out of staking selection and nothing else; you can still send those coins at any time.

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

- [Split a large XRA output](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-split-output.md)
- [Ratecoin Wallet stake not earning](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md)
- [No XRA stake for days](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-no-stake-for-days.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
