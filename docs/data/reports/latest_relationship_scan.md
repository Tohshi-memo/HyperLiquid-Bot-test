# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T02:37:30.001266+00:00`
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

- `market_context_high->unknown_24h` score `544.7951` n `31` status `ready` deltaP `2.0833` edge `45.3857` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.6311` n `33` status `ready` deltaP `1.3904` edge `30.7205` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.854` n `46` status `ready` deltaP `50.6944` edge `5.4832` maxDD `0.0`
- `news_risk_high->unknown_1h` score `55.9107` n `46` status `ready` deltaP `2.7597` edge `4.6562` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2027` n `46` status `ready` deltaP `36.4583` edge `3.9405` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9691` n `31` status `ready` deltaP `43.2292` edge `2.1259` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.3417` n `46` status `ready` deltaP `36.7075` edge `1.1343` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.1038` n `33` status `ready` deltaP `43.0248` edge `1.0829` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.344` n `46` status `ready` deltaP `33.868` edge `0.8418` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.8885` n `46` status `ready` deltaP `60.8469` edge `0.3393` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.5467` n `31` status `ready` deltaP `33.2325` edge `0.4977` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.2137` n `46` status `ready` deltaP `40.2401` edge `0.3818` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.5001` n `46` status `ready` deltaP `25.3646` edge `0.4522` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5726` n `46` status `ready` deltaP `44.7011` edge `0.1712` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.9078` n `33` status `ready` deltaP `22.8613` edge `0.3073` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9025` n `46` status `ready` deltaP `51.2128` edge `0.0799` maxDD `-0.0221`
- `market_context_high->index_24h` score `2.8827` n `31` status `ready` deltaP `21.0685` edge `0.1385` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.7983` n `33` status `ready` deltaP `9.7079` edge `0.1987` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6645` n `46` status `ready` deltaP `33.4106` edge `0.0174` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4409` n `31` status `ready` deltaP `28.9091` edge `0.0373` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
