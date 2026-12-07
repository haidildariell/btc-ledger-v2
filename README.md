# BTC Ledger v2

A paper-trading bot for the make.fun BTC Ledger bounty: trade ETH, SOL and RAY against BTC
over 288 fifteen-minute candles, keep the most BTC after the drawdown-adjusted score.

[![BTC Ledger bounty](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/haidildariell/btc-ledger-v2/rank.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![Reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/haidildariell/btc-ledger-v2/reward.svg)](https://make.fun/bounty/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

## How it trades

- Core: ETH at full size, entered early while its uptrend is intact, protected by a 2.2%
  drawdown brake that fires at most once.
- Overlay: while flat, a market-breadth ramp signal (the whole market igniting at once)
  buys the strongest asset with trailing/hard/momentum-death exits.
- Fallback: one small late ETH trade if the window offered nothing, so the entry always
  clears the minimum-one-trade bar.

Full research, validation numbers and rejected designs: [STRATEGY.md](STRATEGY.md).

## Running

The grader runs `python3 -P -s /bot/main.py` with this directory mounted at /bot. The bot
reads one JSON candle per line on stdin and answers one JSON decision per line on stdout.
Python 3 standard library only; no network, no files, fully deterministic.

## License

MIT — see [LICENSE](LICENSE).
