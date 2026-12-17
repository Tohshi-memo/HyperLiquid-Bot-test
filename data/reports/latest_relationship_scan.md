# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T14:37:46.947856+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8854`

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

- `market_context_high->unknown_24h` score `961.5846` n `33` status `ready` deltaP `3.4722` edge `80.1089` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.2744` n `39` status `ready` deltaP `4.5028` edge `72.8334` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.1027` n `39` status `ready` deltaP `-4.2201` edge `54.9631` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.4936` n `33` status `ready` deltaP `9.1648` edge `26.7363` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.8174` n `38` status `ready` deltaP `4.8692` edge `15.4715` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.0658` n `33` status `ready` deltaP `26.3731` edge `1.229` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.7102` n `33` status `ready` deltaP `24.4634` edge `1.0577` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.0426` n `33` status `ready` deltaP `22.6957` edge `0.6041` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.0421` n `33` status `ready` deltaP `26.9571` edge `0.1989` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.009` n `33` status `ready` deltaP `38.4943` edge `0.2924` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.1836` n `33` status `ready` deltaP `30.9501` edge `0.0835` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.7819` n `39` status `ready` deltaP `30.5689` edge `0.1791` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5838` n `38` status `ready` deltaP `26.9776` edge `0.0585` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.329` n `38` status `ready` deltaP `15.8525` edge `0.0275` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.3095` n `33` status `ready` deltaP `17.2949` edge `0.0929` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `1.2214` n `39` status `ready` deltaP `18.2888` edge `0.014` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.1996` n `39` status `ready` deltaP `19.0784` edge `0.0074` maxDD `-0.1029`
- `market_context_high->metal_4h` score `0.4568` n `33` status `ready` deltaP `10.1303` edge `0.0204` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.439` n `39` status `ready` deltaP `10.0688` edge `0.0223` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3005` n `39` status `ready` deltaP `8.9744` edge `0.0044` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
