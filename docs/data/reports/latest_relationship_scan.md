# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T06:07:34.744873+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9066`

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

- `news_risk_high->unknown_4h` score `830.4571` n `39` status `ready` deltaP `4.0455` edge `69.185` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `559.039` n `39` status `ready` deltaP `-2.8312` edge `46.6152` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `277.6762` n `33` status `ready` deltaP `8.7075` edge `23.0879` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.2098` n `33` status `ready` deltaP `4.3096` edge `16.4246` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.7495` n `39` status `ready` deltaP `36.4717` edge `0.2638` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7639` n `33` status `ready` deltaP `27.0686` edge `0.0729` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.5373` n `39` status `ready` deltaP `20.4229` edge `0.0261` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.2618` n `39` status `ready` deltaP `19.8406` edge `0.0075` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.0885` n `33` status `ready` deltaP `15.0084` edge `0.0798` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0409` n `33` status `ready` deltaP `18.3134` edge `0.0338` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6621` n `33` status `ready` deltaP `12.2644` edge `0.0325` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.3294` n `39` status `ready` deltaP `9.2738` edge `0.0061` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2179` n `39` status `ready` deltaP `7.7823` edge `0.0092` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1885` n `33` status `ready` deltaP `11.2159` edge `-0.0039` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.1963` n `33` status `ready` deltaP `0.0182` edge `0.0226` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4262` n `33` status `ready` deltaP `-1.2158` edge `0.0065` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5468` n `39` status `ready` deltaP `-7.3277` edge `0.0015` maxDD `-0.1536`
- `news_risk_high->fx_1h` score `-0.6031` n `39` status `ready` deltaP `-5.9804` edge `0.0012` maxDD `-0.0917`
- `market_context_high->index_1h` score `-0.6203` n `33` status `ready` deltaP `-3.797` edge `0.0012` maxDD `-0.0993`
- `news_risk_high->index_1h` score `-0.8459` n `39` status `ready` deltaP `-3.0977` edge `-0.0019` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
