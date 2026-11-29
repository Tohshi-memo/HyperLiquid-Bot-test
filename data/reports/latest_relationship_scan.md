# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T05:37:26.223282+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8340`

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

- `market_context_high->equity_24h` score `5.0473` n `31` status `ready` deltaP `7.1796` edge `0.3918` maxDD `-0.1909`
- `market_context_high->metal_24h` score `2.4895` n `31` status `ready` deltaP `27.9234` edge `0.0302` maxDD `-0.0453`
- `market_context_high->fx_1h` score `0.7895` n `72` status `ready` deltaP `12.9491` edge `0.0016` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.2264` n `72` status `ready` deltaP `7.5542` edge `0.0081` maxDD `-0.1673`
- `market_context_high->metal_1h` score `0.1336` n `72` status `ready` deltaP `6.0462` edge `0.0031` maxDD `-0.2485`
- `market_context_high->commodity_1h` score `-0.088` n `72` status `ready` deltaP `2.3287` edge `0.0078` maxDD `-0.4347`
- `market_context_high->equity_1h` score `-0.3863` n `72` status `ready` deltaP `3.6926` edge `-0.0139` maxDD `-2.1532`
- `market_context_high->fx_24h` score `-0.4186` n `31` status `ready` deltaP `1.0641` edge `-0.0204` maxDD `-0.8958`
- `market_context_high->index_1h` score `-0.515` n `72` status `ready` deltaP `-1.9461` edge `-0.0037` maxDD `-0.2813`
- `market_context_high->metal_4h` score `-0.6368` n `72` status `ready` deltaP `2.0326` edge `0.0056` maxDD `-0.4441`
- `market_context_high->commodity_24h` score `-0.7864` n `31` status `ready` deltaP `22.7319` edge `-0.0967` maxDD `-10.1198`
- `market_context_high->index_24h` score `-0.9225` n `31` status `ready` deltaP `-7.2861` edge `0.0244` maxDD `-0.2158`
- `market_context_high->crypto_major_1h` score `-1.3459` n `72` status `ready` deltaP `-5.3643` edge `-0.0093` maxDD `-7.5329`
- `market_context_high->commodity_4h` score `-2.2763` n `72` status `ready` deltaP `-20.2405` edge `0.0009` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.7905` n `72` status `ready` deltaP `-17.5474` edge `-0.1653` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1914` n `72` status `ready` deltaP `-22.7981` edge `-0.0225` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-4.4869` n `72` status `ready` deltaP `-9.8054` edge `-0.1132` maxDD `-11.9607`
- `market_context_high->crypto_major_4h` score `-9.3285` n `72` status `ready` deltaP `-8.8754` edge `-0.2677` maxDD `-22.7068`
- `market_context_high->crypto_major_24h` score `-17.7717` n `31` status `ready` deltaP `-30.5444` edge `-0.7585` maxDD `-33.5076`
- `market_context_high->crypto_alt_4h` score `-19.2736` n `72` status `ready` deltaP `-30.7588` edge `-0.6416` maxDD `-49.4247`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
