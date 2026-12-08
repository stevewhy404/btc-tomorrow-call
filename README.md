[![make.fun · u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![rank](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/stevewhy404/btc-tomorrow-call/rank.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)
[![reward](https://make.fun/badge/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94/stevewhy404/btc-tomorrow-call/reward.svg)](https://make.fun/bounty/u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-btc-tomorrow-sharpest-price-call-wins-b4066a94)

# BTC Tomorrow: Sharpest Price Call Wins

A small Python 3.13 program (standard library only, no network at run time)
that writes tomorrow's BTC call (9 Dec 2026) to `/output/entry.txt`.

## The call

> Tomorrow BTC pushes toward $50,000 as the post-quantum-panic rebound extends into Wednesday's FOMC decision, where a fully priced-in 25bp hike leaves the dot plot and Warsh's press conference as the trigger for a dovish repricing. The call is dead on a daily close below $45,000.

## How it was grounded

Checked live at build time (8 Dec 2026 ~07:05 WIB):

- **Price:** BTC spot ~$47,475 (Binance.US) / ~$47,420 (CoinGecko), +2.2% in 24h, rebounding from the weekend low near $40,800 after the 5 Dec joint OpenAI/Anthropic statement calmed immediate post-quantum fears.
- **Catalyst:** the Federal Reserve's final 2026 rate decision on Wednesday 9 Dec. A 25bp hike to 4.00–4.25% is fully priced in, so the dot plot and Chair Warsh's press conference carry the move.
- **Invalidation:** a daily close below $45,000, just under the $46,390 weekly close.

## Run

```sh
python3 main.py   # writes /output/entry.txt
```

Output is deterministic: two runs produce byte-identical files. Entry is 2 sentences, 279 characters (gate: 1–400).
