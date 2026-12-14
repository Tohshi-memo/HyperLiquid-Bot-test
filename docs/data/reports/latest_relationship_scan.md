# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T05:52:28.418887+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10738`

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

- `news_risk_high->unknown_4h` score `721.903` n `39` status `ready` deltaP `-0.3752` edge `60.1683` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `566.3776` n `45` status `ready` deltaP `3.125` edge `47.1773` maxDD `0.0`
- `market_context_high->unknown_4h` score `357.3694` n `48` status `ready` deltaP `7.3171` edge `29.732` maxDD `0.0`
- `market_context_high->unknown_1h` score `93.539` n `48` status `ready` deltaP `2.4701` edge `7.7855` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.6926` n `45` status `ready` deltaP `29.8959` edge `1.0713` maxDD `-1.6979`
- `market_context_high->crypto_major_24h` score `13.0814` n `45` status `ready` deltaP `24.2361` edge `0.9749` maxDD `-2.3751`
- `market_context_high->equity_24h` score `12.7659` n `45` status `ready` deltaP `27.5` edge `0.919` maxDD `-2.4139`
- `market_context_high->metal_24h` score `3.6473` n `45` status `ready` deltaP `27.6389` edge `0.1667` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.4951` n `45` status `ready` deltaP `29.9652` edge `0.1014` maxDD `-0.126`
- `market_context_high->fx_4h` score `2.3708` n `48` status `ready` deltaP `29.065` edge `0.0251` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1032` n `48` status `ready` deltaP `19.0549` edge `0.0705` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.7446` n `39` status `ready` deltaP `22.0998` edge `0.0322` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.2278` n `48` status `ready` deltaP `13.261` edge `0.0565` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0825` n `39` status `ready` deltaP `17.5383` edge `0.055` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.8854` n `48` status `ready` deltaP `6.1992` edge `0.1189` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.8272` n `39` status `ready` deltaP `14.9625` edge `0.0038` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8034` n `48` status `ready` deltaP `1.7277` edge `0.357` maxDD `-13.5743`
- `market_context_high->fx_24h` score `0.7551` n `45` status `ready` deltaP `17.6389` edge `0.0164` maxDD `-0.3081`
- `market_context_high->fx_1h` score `0.6197` n `48` status `ready` deltaP `14.5833` edge `0.004` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.4721` n `48` status `ready` deltaP `4.4536` edge `0.0987` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
