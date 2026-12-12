# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T01:22:33.308008+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->unknown_24h` score `531.0011` n `31` status `ready` deltaP `2.0833` edge `44.2362` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.2399` n `33` status `ready` deltaP `1.3904` edge `30.6879` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.8108` n `46` status `ready` deltaP `50.6944` edge `5.4796` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.7547` n `46` status `ready` deltaP `2.7597` edge `4.6432` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.9831` n `46` status `ready` deltaP `36.4583` edge `3.9222` maxDD `0.0`
- `market_context_high->equity_24h` score `29.1215` n `31` status `ready` deltaP `43.2292` edge `2.1386` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.4941` n `46` status `ready` deltaP `36.7075` edge `1.147` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `15.9814` n `33` status `ready` deltaP `43.0248` edge `1.0727` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.2216` n `46` status `ready` deltaP `33.868` edge `0.8316` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.9961` n `46` status `ready` deltaP `61.3678` edge `0.3448` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3271` n `31` status `ready` deltaP `33.2325` edge `0.4794` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.0099` n `46` status `ready` deltaP `39.372` edge `0.3706` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.2083` n `46` status `ready` deltaP `25.2121` edge `0.4289` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6558` n `46` status `ready` deltaP `45.3955` edge `0.1735` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `4.8623` n `46` status `ready` deltaP `50.7555` edge `0.0796` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.616` n `33` status `ready` deltaP `22.7088` edge `0.284` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9658` n `31` status `ready` deltaP `21.7629` edge `0.1408` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.8463` n `33` status `ready` deltaP `9.8576` edge `0.2017` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6255` n `46` status `ready` deltaP `32.9533` edge `0.0172` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4433` n `31` status `ready` deltaP `11.9288` edge `0.1711` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
