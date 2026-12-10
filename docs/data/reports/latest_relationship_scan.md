# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T04:07:34.412296+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9590`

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

- `news_risk_high->crypto_major_24h` score `82.8772` n `49` status `ready` deltaP `47.697` edge `6.7001` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `71.193` n `49` status `ready` deltaP `43.4028` edge `5.6434` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.3217` n `31` status `ready` deltaP `51.9817` edge `1.5136` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.3863` n `49` status `ready` deltaP `45.4401` edge `1.3298` maxDD `-0.7099`
- `news_risk_high->unknown_24h` score `18.0683` n `49` status `ready` deltaP `3.2986` edge `1.4837` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.1564` n `49` status `ready` deltaP `31.5735` edge `1.0227` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7805` n `49` status `ready` deltaP `29.7442` edge `0.7797` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.2132` n `31` status `ready` deltaP `30.7976` edge `0.6965` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.305` n `49` status `ready` deltaP `41.3513` edge `0.382` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0853` n `49` status `ready` deltaP `51.5589` edge `0.1776` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8767` n `49` status `ready` deltaP `51.0842` edge `0.1534` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1883` n `31` status `ready` deltaP `17.6598` edge `0.3433` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3504` n `49` status `ready` deltaP `45.9277` edge `0.0753` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6373` n `49` status `ready` deltaP `10.2866` edge `0.2796` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.4127` n `49` status `ready` deltaP `30.6838` edge `0.0146` maxDD `-0.1146`
- `market_context_high->equity_4h` score `1.7795` n `31` status `ready` deltaP `16.3454` edge `0.0917` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7315` n `31` status `ready` deltaP `22.3889` edge `0.0262` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.7069` n `31` status `ready` deltaP `20.6382` edge `0.0229` maxDD `-0.1266`
- `news_risk_high->crypto_alt_1h` score `1.6036` n `49` status `ready` deltaP `6.8037` edge `0.1846` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5551` n `49` status `ready` deltaP `22.6139` edge `0.0138` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
