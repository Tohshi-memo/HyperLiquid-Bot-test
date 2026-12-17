# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T07:52:27.137995+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9082`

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

- `news_risk_high->unknown_4h` score `848.6184` n `39` status `ready` deltaP `4.5028` edge `70.6954` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `623.1382` n `39` status `ready` deltaP `-2.8312` edge `51.9568` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `295.8376` n `33` status `ready` deltaP `9.1648` edge `24.5983` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `202.9217` n `33` status `ready` deltaP `4.9084` edge `16.8966` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `3.567` n `39` status `ready` deltaP `35.2564` edge `0.2485` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7939` n `33` status `ready` deltaP `27.368` edge `0.0734` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.4499` n `39` status `ready` deltaP `19.6608` edge `0.0239` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.3032` n `39` status `ready` deltaP `20.2979` edge `0.0079` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1011` n `33` status `ready` deltaP `15.1608` edge `0.0804` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.0308` n `33` status `ready` deltaP `18.1637` edge `0.0335` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.6053` n `33` status `ready` deltaP `11.5023` edge `0.0303` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2966` n `39` status `ready` deltaP `8.8247` edge `0.0049` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2305` n `39` status `ready` deltaP `7.9347` edge `0.0098` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.2154` n `33` status `ready` deltaP `11.6732` edge `-0.0035` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.2095` n `33` status `ready` deltaP `0.0182` edge `0.0215` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.4589` n `33` status `ready` deltaP `-1.6649` edge `0.0053` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5569` n `39` status `ready` deltaP `-7.4774` edge `0.0012` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.6218` n `33` status `ready` deltaP `-3.797` edge `0.001` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.628` n `39` status `ready` deltaP `-6.4295` edge `0.001` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8483` n `39` status `ready` deltaP `-3.0977` edge `-0.0021` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
