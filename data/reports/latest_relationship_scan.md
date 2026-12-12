# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T01:07:26.610177+00:00`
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

- `market_context_high->unknown_24h` score `525.9467` n `31` status `ready` deltaP `2.0833` edge `43.815` maxDD `0.0`
- `market_context_high->unknown_4h` score `367.8727` n `33` status `ready` deltaP `1.3904` edge `30.6573` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.8348` n `46` status `ready` deltaP `50.6944` edge `5.4816` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.4079` n `46` status `ready` deltaP `2.61` edge `4.6153` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.9603` n `46` status `ready` deltaP `36.4583` edge `3.9203` maxDD `0.0`
- `market_context_high->equity_24h` score `29.1467` n `31` status `ready` deltaP `43.2292` edge `2.1407` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.5193` n `46` status `ready` deltaP `36.7075` edge `1.1491` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `15.9934` n `33` status `ready` deltaP `43.0248` edge `1.0737` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.2336` n `46` status `ready` deltaP `33.868` edge `0.8326` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `9.0069` n `46` status `ready` deltaP `61.3678` edge `0.3457` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.3043` n `31` status `ready` deltaP `33.2325` edge `0.4775` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `6.9708` n `46` status `ready` deltaP `39.1984` edge `0.3685` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.1735` n `46` status `ready` deltaP `25.2121` edge `0.426` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.6745` n `46` status `ready` deltaP `45.5692` edge `0.1739` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `4.8623` n `46` status `ready` deltaP `50.7555` edge `0.0796` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `4.5812` n `33` status `ready` deltaP `22.7088` edge `0.2811` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9845` n `31` status `ready` deltaP `21.9366` edge `0.1412` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.8835` n `33` status `ready` deltaP `9.8576` edge `0.2048` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6133` n `46` status `ready` deltaP `32.8009` edge `0.0172` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.4541` n `31` status `ready` deltaP `11.9288` edge `0.172` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
