# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T08:22:32.236528+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11528`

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

- `news_risk_high->unknown_24h` score `963.3269` n `59` status `ready` deltaP `6.7708` edge `80.2321` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.5529` n `113` status `ready` deltaP `3.9256` edge `4.4455` maxDD `-0.3812`
- `market_context_high->equity_24h` score `8.1808` n `63` status `ready` deltaP `34.2014` edge `0.6955` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.397` n `74` status `ready` deltaP `-3.9569` edge `0.4204` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.1996` n `63` status `ready` deltaP `37.8968` edge `0.0545` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.6897` n `113` status `ready` deltaP `17.9041` edge `0.1372` maxDD `-6.5932`
- `news_risk_high->metal_24h` score `1.588` n `59` status `ready` deltaP `28.6694` edge `-0.0177` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0779` n `74` status `ready` deltaP `20.1672` edge `-0.0014` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7525` n `74` status `ready` deltaP `17.4357` edge `0.0044` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.735` n `63` status `ready` deltaP `12.1776` edge `0.1125` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.6389` n `74` status `ready` deltaP `11.5593` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4538` n `113` status `ready` deltaP `12.1667` edge `0.0192` maxDD `-2.3332`
- `market_context_high->index_1h` score `0.1025` n `125` status `ready` deltaP `11.7497` edge `0.0018` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.0017` n `113` status `ready` deltaP `4.8376` edge `0.0142` maxDD `-0.7333`
- `market_context_high->crypto_major_24h` score `-0.0088` n `63` status `ready` deltaP `6.4981` edge `0.3918` maxDD `-28.233`
- `news_risk_high->fx_24h` score `-0.2209` n `59` status `ready` deltaP `6.9327` edge `0.009` maxDD `-0.3496`
- `news_risk_high->crypto_alt_1h` score `-0.2828` n `74` status `ready` deltaP `5.4014` edge `0.0263` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3566` n `74` status `ready` deltaP `-2.553` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
