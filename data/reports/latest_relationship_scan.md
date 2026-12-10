# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T05:37:28.292541+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9460`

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

- `news_risk_high->crypto_major_24h` score `81.7907` n `49` status `ready` deltaP `46.6554` edge `6.6165` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `70.4173` n `49` status `ready` deltaP `42.3611` edge `5.5857` maxDD `0.0`
- `news_risk_high->unknown_24h` score `46.9235` n `49` status `ready` deltaP `3.2986` edge `3.8883` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.9809` n `31` status `ready` deltaP `51.9817` edge `1.4852` maxDD `0.0`
- `news_risk_high->equity_24h` score `18.7726` n `49` status `ready` deltaP `44.3984` edge `1.2856` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8156` n `49` status `ready` deltaP `31.5735` edge `0.9943` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.3353` n `49` status `ready` deltaP `28.8296` edge `0.7487` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.768` n `31` status `ready` deltaP `29.883` edge `0.6655` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.281` n `49` status `ready` deltaP `41.3513` edge `0.38` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.9468` n `49` status `ready` deltaP `50.5173` edge `0.173` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.7225` n `49` status `ready` deltaP `50.0425` edge `0.1475` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9364` n `31` status `ready` deltaP `17.061` edge `0.3263` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3212` n `49` status `ready` deltaP `45.6228` edge `0.0749` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.4261` n `49` status `ready` deltaP `30.8363` edge `0.0147` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3854` n `49` status `ready` deltaP `9.6878` edge `0.2626` maxDD `-8.2723`
- `market_context_high->equity_4h` score `1.8287` n `31` status `ready` deltaP `16.3454` edge `0.0958` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.7449` n `31` status `ready` deltaP `22.5414` edge `0.0263` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.6887` n `31` status `ready` deltaP `20.4858` edge `0.0224` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5441` n `49` status `ready` deltaP `22.4614` edge `0.0139` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3302` n `49` status `ready` deltaP `5.9055` edge `0.1678` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
