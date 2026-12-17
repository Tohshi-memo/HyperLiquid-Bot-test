# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T11:37:29.906520+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8808`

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

- `market_context_high->unknown_24h` score `1051.2608` n `31` status `ready` deltaP `3.8194` edge `87.5796` maxDD `0.0`
- `news_risk_high->unknown_4h` score `857.597` n `39` status `ready` deltaP `4.6553` edge `71.4426` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `633.1061` n `39` status `ready` deltaP `-3.8729` edge `52.7944` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `304.8162` n `33` status `ready` deltaP `9.3173` edge `25.3455` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8152` n `33` status `ready` deltaP `5.5072` edge `18.0504` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.4377` n `31` status `ready` deltaP `26.6969` edge `1.1745` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.1913` n `31` status `ready` deltaP `24.7871` edge `1.0123` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.075` n `31` status `ready` deltaP `23.8016` edge `0.5161` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.0657` n `31` status `ready` deltaP `27.8674` edge `0.1948` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0119` n `31` status `ready` deltaP `39.6002` edge `0.2854` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2252` n `31` status `ready` deltaP `31.8605` edge `0.0809` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `3.1461` n `39` status `ready` deltaP `32.6523` edge `0.2119` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.614` n `33` status `ready` deltaP `26.3201` edge `0.0654` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.5021` n `39` status `ready` deltaP `20.1181` edge `0.0252` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2638` n `33` status `ready` deltaP `16.6852` edge `0.0911` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1936` n `39` status `ready` deltaP `19.0784` edge `0.0069` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0433` n `33` status `ready` deltaP `18.3134` edge `0.0341` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6393` n `33` status `ready` deltaP `11.9596` edge `0.0316` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.3932` n `39` status `ready` deltaP `9.4591` edge `0.0205` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3364` n `39` status `ready` deltaP `9.4235` edge `0.006` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
