# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T06:22:46.372049+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6069`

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

- `news_risk_high->unknown_4h` score `953.3606` n `39` status `ready` deltaP `5.5699` edge `79.4168` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `592.4166` n `31` status `ready` deltaP `3.4722` edge `49.3449` maxDD `0.0`
- `news_risk_high->unknown_24h` score `543.4575` n `39` status `ready` deltaP `-4.2201` edge `45.326` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `229.0504` n `36` status `ready` deltaP `4.1417` edge `19.0791` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `14.5134` n `39` status `ready` deltaP `7.9879` edge `1.1733` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.5691` n `31` status `ready` deltaP `19.5788` edge `0.7329` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.7878` n `31` status `ready` deltaP `15.933` edge `0.5377` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.3257` n `31` status `ready` deltaP `35.8087` edge `0.2149` maxDD `-0.1186`
- `market_context_high->crypto_alt_1h` score `2.8511` n `36` status `ready` deltaP `29.1251` edge `0.0645` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.809` n `31` status `ready` deltaP `22.6591` edge `0.1248` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.5926` n `31` status `ready` deltaP `18.246` edge `0.1796` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3752` n `31` status `ready` deltaP `27.5202` edge `0.039` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4839` n `36` status `ready` deltaP `11.416` edge `0.0797` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.425` n `36` status `ready` deltaP `16.3673` edge `0.0314` maxDD `-0.4077`
- `news_risk_high->commodity_24h` score `1.112` n `39` status `ready` deltaP `22.4092` edge `0.0194` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.1035` n `39` status `ready` deltaP `18.0113` edge `0.0065` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.0292` n `39` status `ready` deltaP `17.2217` edge `0.0051` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.2234` n `39` status `ready` deltaP `8.2259` edge `-0.0005` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1102` n `39` status `ready` deltaP `6.7152` edge `0.0025` maxDD `-0.3182`
- `market_context_high->equity_4h` score `0.0945` n `36` status `ready` deltaP `-9.6715` edge `0.1502` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
