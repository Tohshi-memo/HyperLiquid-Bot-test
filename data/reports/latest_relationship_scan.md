# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T01:37:29.306763+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4227`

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

- `market_context_high->unknown_4h` score `977.2103` n `51` status `ready` deltaP `3.6585` edge `81.4098` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.5822` n `51` status `ready` deltaP `3.7131` edge `19.0324` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.308` n `51` status `ready` deltaP `69.9653` edge `5.2259` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.903` n `51` status `ready` deltaP `65.2778` edge `4.4734` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1368` n `51` status `ready` deltaP `38.1944` edge `2.0901` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4433` n `51` status `ready` deltaP `49.7998` edge `1.7636` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.1371` n `51` status `ready` deltaP `45.0532` edge `1.3522` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0091` n `51` status `ready` deltaP `35.6229` edge `0.4578` maxDD `-1.229`
- `market_context_high->index_24h` score `6.1893` n `51` status `ready` deltaP `40.4514` edge `0.2461` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0872` n `51` status `ready` deltaP `40.3595` edge `0.6037` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.5262` n `39` status `ready` deltaP `19.563` edge `0.5617` maxDD `-14.8704`
- `news_risk_high->fx_4h` score `3.035` n `39` status `ready` deltaP `35.1274` edge `0.0287` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.0749` n `51` status `ready` deltaP `20.9828` edge `0.0607` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9294` n `51` status `ready` deltaP `10.5906` edge `0.2971` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4418` n `51` status `ready` deltaP `7.2825` edge `0.2328` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `1.022` n `51` status `ready` deltaP `8.6298` edge `0.2019` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `0.6537` n `51` status `ready` deltaP `-0.5607` edge `0.1712` maxDD `-6.039`
- `news_risk_high->crypto_major_4h` score `0.4441` n `39` status `ready` deltaP `8.3216` edge `0.272` maxDD `-17.6435`
- `market_context_high->commodity_4h` score `0.4033` n `51` status `ready` deltaP `5.1381` edge `0.0756` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
