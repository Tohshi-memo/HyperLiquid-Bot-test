# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T17:37:23.980444+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10384`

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

- `market_context_high->unknown_24h` score `907.515` n `33` status `ready` deltaP `2.2569` edge `75.6112` maxDD `0.0`
- `market_context_high->unknown_4h` score `313.3987` n `37` status `ready` deltaP `3.6997` edge `26.1024` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `113.8722` n `42` status `ready` deltaP `4.6834` edge `9.4735` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.1272` n `42` status `ready` deltaP `48.0903` edge `5.44` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.1612` n `42` status `ready` deltaP `36.2847` edge `3.9382` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8517` n `33` status `ready` deltaP `40.4514` edge `2.0513` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.2422` n `42` status `ready` deltaP `33.3085` edge `0.982` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `12.845` n `37` status `ready` deltaP `32.5231` edge `0.8896` maxDD `-1.8802`
- `market_context_high->crypto_alt_24h` score `11.6636` n `33` status `ready` deltaP `33.2544` edge `0.7573` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `10.4469` n `42` status `ready` deltaP `29.3699` edge `0.7137` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.7903` n `42` status `ready` deltaP `48.4127` edge `0.4587` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3823` n `42` status `ready` deltaP `58.2093` edge `0.3147` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `5.2759` n `37` status `ready` deltaP `26.3967` edge `0.3144` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.1249` n `42` status `ready` deltaP `53.5278` edge `0.083` maxDD `-0.0221`
- `news_risk_high->crypto_alt_4h` score `5.0048` n `42` status `ready` deltaP `24.2088` edge `0.3353` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.7712` n `42` status `ready` deltaP `38.4176` edge `0.1463` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.8308` n `33` status `ready` deltaP `34.4382` edge `0.0435` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.8025` n `42` status `ready` deltaP `35.0464` edge `0.018` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4053` n `33` status `ready` deltaP `16.5562` edge `0.1288` maxDD `-0.432`
- `market_context_high->crypto_major_24h` score `2.0633` n `33` status `ready` deltaP `14.757` edge `0.3202` maxDD `-16.7312`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
