![Ratecoin Wallet stake not earning article banner](assets/ratecoin-wallet-stake-not-earning-article-banner.png)

# Ratecoin Wallet stake not earning: six checks in order

Find which single condition is false before you change anything.

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |


Run the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> and check one output at a time, not the whole balance.

An XRA output stakes only when six conditions hold at the same moment: the wallet is synced, the output is mature, at least four hours old, holding unspent weight, in an unlocked and online wallet, and not individually stopped. Five of the six are answered by looking at one output, not at your balance. Run the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a>, whose per-output view shows all six states on one row.

<!-- ARTICLE-BODY-BEGIN -->

## Six checks in the order that finds the cause

Open the <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest">latest Ratecoin Wallet release</a> and read the six rows against one output row in the per-output view.

| Check | What it looks like | What to do |
|---|---|---|
| Is it synced? | Height is behind or headers still download | Finish the sync first; nothing can stake before that |
| Is it mature? | Coins arrived or were paid by a stake recently | Wait 50 blocks, about two and a half hours |
| Is it four hours old? | Coins sat for only an hour or two | Wait; the minimum age clock finishes last |
| Did it just stake? | A reward landed and the coins look idle | Nothing is broken; the weight was spent and the clock restarted |
| Is the wallet online and unlocked? | One output never stakes while others do | Keep the client running and unlock it while it stakes |
| Was the output stopped? | Every other output stakes and this one never does | Resume the output instead of waiting |

The first row hides behind the others: an unsynced wallet cannot stake, so a stalled client looks exactly like a staking problem. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md">Ratecoin Wallet not syncing guide</a> separates the five sync states before you look at staking settings.

## Maturity and minimum age are two clocks

Maturity is a confirmation rule: 50 blocks must pass before an output can be spent at all, about two and a half hours at a three-minute block target. Minimum age is a staking rule: an output cannot be selected before it is four hours old. Both clocks start at the same block, so maturity always clears first.

If you are waiting on coins paid by a stake, the rule that delays you is the four-hour minimum, not the 50 blocks. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md">guide to coinbase maturity and staking age</a> puts both clocks side by side on one output.

## When one output never stakes

Check the individual output, not the balance. An output stopped from staking stays that way until it is resumed, and the rest of the wallet keeps staking without it. Open the per-output view, find the row marked stopped, and resume it. The <a href="https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md">Ratecoin Wallet coin control guide</a> shows the stop and resume actions.

An output can also be eligible and still wait a long time. Weight changes the odds of selection; it does not schedule a block. Two outputs at the same age tier can wait very different lengths of time.

## FAQ

### Can anyone recover a missed stake for me?

No. No service credits rewards that did not happen, and no support process needs your file or passphrase. A stake that did not occur was not selected in the draw.

### Can anyone release coins held by maturity?

No. Maturity is a consensus rule of the chain. Coins wait 50 blocks and no client, pool or person can release them earlier.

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

- [Why Ratecoin Wallet will not sync](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md)
- [Coinbase maturity and staking age](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-minimum-age-maturity.md)
- [Coin control in Ratecoin Wallet](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md)
- [Download the Ratecoin Wallet release](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest)
