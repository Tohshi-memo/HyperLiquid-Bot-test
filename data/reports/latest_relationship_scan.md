# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T06:52:32.185296+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10709`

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

- `market_context_high->unknown_24h` score `987.3268` n `48` status `ready` deltaP `3.125` edge `82.2564` maxDD `0.0`
- `news_risk_high->unknown_4h` score `731.7198` n `39` status `ready` deltaP `0.2345` edge `60.9823` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `367.1861` n `48` status `ready` deltaP `7.9268` edge `30.546` maxDD `0.0`
- `market_context_high->unknown_1h` score `98.7938` n `48` status `ready` deltaP `2.1707` edge `8.2254` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.2447` n `48` status `ready` deltaP `25.1736` edge `1.0019` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `7.1178` n `48` status `ready` deltaP `19.0972` edge `0.8635` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.848` n `48` status `ready` deltaP `22.2222` edge `0.8156` maxDD `-5.197`
- `market_context_high->fx_4h` score `2.344` n `48` status `ready` deltaP `28.7601` edge `0.0249` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1554` n `48` status `ready` deltaP `19.5122` edge `0.0718` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9115` n `48` status `ready` deltaP `23.0902` edge `0.1454` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.8336` n `48` status `ready` deltaP `24.8264` edge `0.0941` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7968` n `39` status `ready` deltaP `22.5571` edge `0.0335` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2482` n `48` status `ready` deltaP `13.261` edge `0.0582` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0328` n `39` status `ready` deltaP `16.9286` edge `0.0527` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.9362` n `48` status `ready` deltaP `6.504` edge `0.1211` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `0.8567` n `48` status `ready` deltaP `2.0326` edge `0.3618` maxDD `-13.5743`
- `market_context_high->fx_24h` score `0.8425` n `48` status `ready` deltaP `13.8889` edge `0.0148` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8004` n `39` status `ready` deltaP `14.6576` edge `0.0036` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6361` n `48` status `ready` deltaP `14.8827` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4791` n `48` status `ready` deltaP `4.4536` edge `0.0996` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
