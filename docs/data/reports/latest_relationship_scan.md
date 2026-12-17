# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T13:52:29.340492+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8838`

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

- `market_context_high->unknown_24h` score `954.9978` n `33` status `ready` deltaP `3.4722` edge `79.56` maxDD `0.0`
- `news_risk_high->unknown_4h` score `867.9912` n `39` status `ready` deltaP `4.5028` edge `72.3098` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `652.5159` n `39` status `ready` deltaP `-4.2201` edge `54.4142` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `315.2104` n `33` status `ready` deltaP `9.1648` edge `26.2127` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.7364` n `36` status `ready` deltaP `4.2914` edge `16.4686` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.4471` n `33` status `ready` deltaP `26.894` edge `1.2573` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.2319` n `33` status `ready` deltaP `24.9842` edge `1.0977` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.4742` n `33` status `ready` deltaP `23.2166` edge `0.6366` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.1677` n `33` status `ready` deltaP `27.4779` edge `0.2059` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.0984` n `33` status `ready` deltaP `39.0152` edge `0.3004` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2708` n `33` status `ready` deltaP `31.471` edge `0.0873` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.8714` n `39` status `ready` deltaP `31.0898` edge `0.1871` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8115` n `36` status `ready` deltaP `28.4431` edge `0.0677` maxDD `-0.8425`
- `market_context_high->commodity_4h` score `1.3` n `33` status `ready` deltaP `17.1425` edge `0.0927` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `1.288` n `39` status `ready` deltaP `18.7461` edge `0.0165` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1814` n `39` status `ready` deltaP `18.9259` edge `0.0069` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0962` n `36` status `ready` deltaP `19.0619` edge `0.0359` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.5001` n `33` status `ready` deltaP `10.5876` edge `0.0229` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4295` n `39` status `ready` deltaP `9.9164` edge `0.0221` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.292` n `39` status `ready` deltaP `8.8247` edge `0.0043` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
